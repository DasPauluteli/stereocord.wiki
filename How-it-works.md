# How it works

## The problem with the original approach

The upstream project shipped a table of file offsets per Discord build:

```
OFFSET_CommitAudioCodec_StereoCheck1_Imm0=0x39C300
OFFSET_CreateAudioFrame_Channels_MovImm2=0x390070
...
```

Those offsets are correct for exactly one binary. When Discord shipped a new
build they went stale, and the fallback was to download a known-good
`discord_voice.node` from GitHub and install it over the user's module — which
replaces the voice engine with one from a different Discord build, leaving the
patches applying cleanly to a binary the rest of the client was never paired
with. It also breaks Discord's updater, which ships module updates as binary
deltas and verifies the SHA-256 of the file it is about to patch.

## Resolution

Each patch site is described by what it *is*, and located at run time.

**Symbols first.** Every `discord_voice.node` examined ships a full `.symtab` —
around 64k function symbols, covering the bundled Opus and WebRTC code by name
and Discord's own C++ under its mangled names. Seventeen sites are just a
function entry — `downmix_and_resample`, `hp_cutoff`, `dc_reject`,
`webrtc::HighPassFilter::Process`, `AudioEncoderOpusConfig::IsOk`, and the
twelve capture-processing and network-adaptor bypasses — so a symbol lookup is
the whole job.

**Signatures scoped to a function.** The rest need a specific instruction inside
a function — an immediate operand, usually. Those search a byte pattern, but
only within the extent of a named symbol, so a pattern that would match twice
across a 100 MB binary cannot. `CELT_Force` searches inside `opus_encoder_init`;
`WebRtcOpus_SetBitRate`'s value argument searches inside the function of the
same name.

**Whole-file scanning as fallback.** If a binary is stripped, or a site's
function was inlined away, the same patterns run across the whole file with
explicit disambiguation rules (expected match count, or proximity to an
already-resolved anchor).

`scan -v` reports which route each site took.

## Validation

A signature can match somewhere unintended. Every site therefore declares the
bytes it expects to find, including the already-patched form, and the run is
abandoned before anything is written if what is actually there does not match.
After writing, the file is read back and every edit compared against what was
supposed to land.

Sites are also marked critical or not. The critical ones decide whether audio is
mono or stereo; the rest are quality refinements. When only non-critical sites
are missing the tool proceeds and says so. When a critical one is missing it
refuses, because a client that negotiates stereo and still sends one channel is
worse than one that does neither.

## The injected filters

Two sites replace a function body rather than an operand: libopus' `hp_cutoff`
and `dc_reject`, the encoder's input high-pass and DC-rejection filters.
Replacing them with a straight copy is what makes the result "filterless".

Each replacement also writes four `OpusEncoder` fields before copying — pinning
CELT mode and clearing the carried-over prediction state on every call rather
than only at encoder init. `hp_mem` sits at a fixed offset inside
`OpusEncoder`, so the encoder base is a constant displacement from the pointer
the caller already passes in.

Upstream compiled a C++ file at install time with whatever `g++`/`clang++` the
machine had and copied the resulting function bodies into the binary, making the
injected bytes depend on the host toolchain. Here they are emitted byte by byte
([`src/shellcode.rs`](https://github.com/DasPauluteli/stereocord/blob/main/src/shellcode.rs)), so the same input always produces the same patch and no
compiler is required:

```
mov  dword [rcx+0x10],  1002      ; st->mode = MODE_CELT_ONLY
mov  dword [rcx-0x36e4], -1       ; st->prev_mode
mov  dword [rcx-0x36e0], -1       ; st->prev_channels
mov  dword [rcx-0x36cc], 0        ; st->prev_framesize
mov  r11d, r9d
imul r11d, r8d                    ; channels * len
test r11d, r11d
jle  done
movss xmm1, [rip+gain]
xor  eax, eax
loop:
movss xmm0, [rdi+rax*4]
mulss xmm0, xmm1
movss [rdx+rax*4], xmm0
add  eax, 1
cmp  eax, r11d
jl   loop
done:
ret
```

Both replacements are around 92 bytes against function bodies of 400+, so the
tail of the original is simply left as unreachable code.

## When the filters are inlined

Newer builds (1.0.155 onward) inline both filters into
`opus_encode_frame_native`, leaving no function to replace. Neither needs one.

**`hp_cutoff` is unreachable.** libopus only calls it in VOIP mode:

```c
if (st->application == OPUS_APPLICATION_VOIP)
   hp_cutoff(pcm, cutoff_Hz, ...);
else
   dc_reject(pcm, 3, ...);
```

which compiles to a `cmp DWORD PTR [r12+0x70], 0x800` followed by a `jne` past
the inlined `hp_cutoff`. The `OpusConfig_Application` patch selects kAudio, so
that branch is never taken and there is nothing left to bypass.

**`dc_reject` is neutralised through its coefficient.** It computes
`coef = 6.3 * cutoff_Hz / Fs`, then `coef2 = 1 - coef`, and runs
`out = x - m` with `m = coef*x + coef2*m`. The compiler folds `6.3 * 3` into a
single `float` constant of 18.9 in `.rodata`, loaded by exactly one
instruction. Writing 0.0 there gives `coef = 0` and `coef2 = 1`, so `m` never
leaves its initial zero and the filter passes the signal through unchanged.

One four-byte constant replaces an entire injected function, and it is located
by following the RIP-relative displacement of the `movss` that loads it rather
than by a fixed offset. What the original approach needed 92 bytes of injected
code and a compiler to achieve, this does with a single float — on the builds
where the old approach cannot work at all.

## Holding stereo against the network adaptor

Most sites are set before a call starts. This one exists because WebRTC can take
stereo away again while the call is running.

When signalling supplies an `audio_network_adaptor_config` naming a
`ChannelController` — the module logs `Audio network adaptor enabled on SSRC` —
the adaptor is polled with the current uplink estimate and gets to override the
encoder's frame length, bitrate, FEC, DTX **and channel count**.
`webrtc::ChannelController::MakeDecision` is the channel arm, and it is a
33-instruction function that has been byte-identical from 1.0.153 through
1.0.158:

```
mov  rax, [rdi+0x20]        ; channels_to_encode_
cmp  byte [rdi+0x2c], 1     ; uplink estimate valid?
jne  out
cmp  rax, 1
je   maybe_upgrade
cmp  rax, 2
jne  out
mov  edx, [rdi+0x28]        ; uplink_bandwidth_bps_
mov  ecx, 1
mov  eax, 2
cmp  edx, [rdi+0x1c]        ; channel_2_to_1_bandwidth_bps
jle  commit                 ; <- the downgrade
jmp  out
maybe_upgrade:
...
mov  rax, [rdi+0x8]         ; num_encoder_channels
cmp  rax, 2
mov  ecx, 2
cmovb rcx, rax              ; min(2, num_encoder_channels)
commit:
mov  [rdi+0x20], rcx
mov  rax, rcx
out:
mov  [rsi+0x20], rax        ; config->num_channels
mov  byte [rsi+0x28], 1     ; ...has_value
ret
```

The result lands on the encoder as
`opus_encoder_ctl(OPUS_SET_FORCE_CHANNELS, 1)`, and from there libopus folds the
two channels to `(L+R)/2` itself. Nothing else in the catalogue covers it: the
offer still advertises `stereo=1`, the capture frame still carries two channels,
`AudioEncoderOpusConfig::num_channels` is still 2 — the adaptor has simply
stopped using the second one. Symptomatically this is stereo that collapses
partway into a call and comes back later, which reads like the patch wearing off
rather than like congestion control doing its job.

`ChannelController_ForceStereo` writes two `nop`s over the `jle`, so the
fall-through `jmp` runs instead and the function exits with the count unchanged
at 2.

**Why not pin the written value to 2 instead.** `OPUS_SET_FORCE_CHANNELS`
rejects a count above the encoder's own `st->channels` with `OPUS_BAD_ARG`, and
`AudioEncoderOpusImpl::ApplyAudioNetworkAdaptor` wraps that call in an
`RTC_CHECK` — a rejection aborts the client. Writing 2 unconditionally would do
exactly that on any encoder that really is mono. Deleting only the downgrade
leaves the `min(2, num_encoder_channels)` clamp on the upgrade path intact, so
the patch is inert rather than fatal wherever the encoder has one channel.

**Why it is not critical.** Stereo is negotiated and encoded without it; the
downgrade only fires once the uplink estimate falls below
`channel_2_to_1_bandwidth_bps`. Marking it critical would mean refusing to patch
a build that lacks it, which is a worse trade than patching everything else and
saying so. `patch` reports the difference in its summary line — `stereo` alone
versus `stereo (held against the network adaptor)`.

**Why it is not opt-in.** Pinning the channel count does override a congestion
decision, but the bitrate patch already overrides the adaptor's other arm:
`WebRtcOpus_SetBitRate` has its value argument replaced, so whatever the
`BitrateController` asks for is discarded in favour of the configured rate.
Leaving the channel arm adaptive while the bitrate arm is pinned gives the worst
of both — mono at 248 kbps. Anyone genuinely uplink-constrained wants a lower
`--bitrate`, not an adaptive channel count.

If a build has no `ChannelController` at all, the site reports `n/a` rather than
missing: `MakeDecision` is virtual and cannot be inlined away, so neither symbol
nor signature present means the adaptor has no channel arm to downgrade with.

## Frame size, and what was inherited rather than chosen

The upstream project forced 10 ms Opus frames, and that choice was carried over
here without being re-examined. It should not have been.

At a fixed bitrate, a 10 ms frame spends the same per-frame side information —
TOC byte, coarse energy, band allocation — over half as many samples as a 20 ms
one, so proportionally less of the budget reaches the signal. On the wire the
packet rate doubles: 100 packets/second instead of 50, each carrying RTP (12) +
Discord's crypto tag + UDP (8) + IP (20), which takes per-packet overhead from
roughly 25 kbps to roughly 50 kbps on top of an already high payload rate. What
it buys is about 10 ms of latency, which is not what this tool is for.

`AudioEncoderOpusConfig` already defaults to 20 ms, so the correct patch is no
patch. `IsOk` only requires `frame_size_ms % 10 == 0`, so nothing downstream
objects.

## Encoder locks

Every `WebRtcOpus_*` setter is the same handful of instructions around a single
`opus_encoder_ctl`:

```
test rdi, rdi
je   bail
push rbp
mov  rbp, rsp
mov  edx, esi          ; <- the caller's value
mov  rax, [rdi]
...
mov  esi, <request>    ; OPUS_SET_COMPLEXITY, OPUS_SET_BANDWIDTH, ...
xor  eax, eax
call opus_encoder_ctl
```

Each is called from several places — the encoder constructor, the SDP
reconfigure path, and the audio network adaptor — so overwriting the six-byte
prologue with `push rbp; mov edx, <constant>` pins the setting for all of them
at once. That is the same trick the bitrate lock already used; the request
constant in the signature is what tells the otherwise identical wrappers apart.

| Site | Request | Pinned to |
| --- | --- | --- |
| `WebRtcOpus_Complexity_Max` | `OPUS_SET_COMPLEXITY` | 10 (Discord ships 9) |
| `WebRtcOpus_Bandwidth_Fullband` | `OPUS_SET_BANDWIDTH` | `OPUS_BANDWIDTH_FULLBAND` |
| `WebRtcOpus_PacketLoss_Zero` | `OPUS_SET_PACKET_LOSS_PERC` | 0 |

The packet-loss one matters more than it looks. WebRTC feeds the measured uplink
loss fraction into it, and libopus answers by trading audio bits for robustness —
in CELT that means wider spreading and a more conservative allocation, so it is
audible even with no SILK and no inband FEC in play.

`WebRtcOpus_EnableFec` and `WebRtcOpus_EnableDtx` are shaped differently: they
take no value argument, hardcoding `1` in each of their two arms. There the edit
is that immediate, turning `OPUS_SET_INBAND_FEC(1)` into `(0)`, so the enable
path disables instead. FEC spends payload on redundancy that only pays off under
loss; DTX stops transmitting during what it judges to be silence, which on music
is a gate that chews reverb tails and fades.

## A field that was being patched by accident

`OpusConfig_Application` is supposed to select `OPUS_APPLICATION_AUDIO` over
VOIP. For a long time it wrote to the wrong offset. `AudioEncoderOpusConfig` is:

| off | field |
| --- | --- |
| 0x00 | `frame_size_ms` |
| 0x04 | `sample_rate_hz` |
| 0x08 | `num_channels` |
| 0x10 | `application` |
| 0x14 | `bitrate_bps` value |
| 0x18 | `bitrate_bps` engaged flag |

The site wrote `1` to **0x18** — the engaged flag of the
`std::optional<int> bitrate_bps` that starts at 0x14, which is already `1`. A
no-op. `application` at 0x10 is the low half of the same `movabs` that carries
the default bitrate in its high half, and it stayed `0` = kVoip.

The layout is confirmed by `IsOk`, which uses `cmpb $1, 0x18(%rdi)` as its "has a
bitrate" test, and by `WebRtcOpus_EncoderCreate`, which maps 0 to
`OPUS_APPLICATION_VOIP` (2048) and 1 to `OPUS_APPLICATION_AUDIO` (2049).

The consequence was worse than the bug. `opus_encode_frame_native` branches on
exactly that field:

```
cmpl $0x800, 0x70(%r12)   ; st->application == OPUS_APPLICATION_VOIP?
jne  dc_reject
...                       ; inlined hp_cutoff
```

So on every build that inlines `hp_cutoff` — 1.0.155 onward — the encoder stayed
in VOIP mode, libopus' high-pass ran unpatched on every frame, the zeroed
`dc_reject` coefficient sat on a branch that was never taken, and the tool
printed "filters bypassed". 1.0.153 was unaffected, because `hp_cutoff` was a
real function there and got replaced outright. The regression arrived silently
when the function was inlined and the "not needed on this build" excuse took
over.

## What Discord does to the signal before the encoder sees it

Everything above is about how the signal is encoded. WebRTC's audio processing
module runs first, and what it removes is not recoverable afterwards:

- **AGC** rides your level up and down. There are two generations of it running
  side by side — AGC1 (`AgcManagerDirect` and its per-channel `MonoAgc`) and AGC2
  (`GainController2` plus `AdaptiveDigitalGainController`) — along with an
  `InputVolumeController` that moves the operating system's own capture slider.
- **Noise suppression** (`NoiseSuppressor`) is spectral subtraction tuned for
  speech. Room tone, reverb tails and fade-outs are exactly what it is built to
  delete.
- **Echo cancellation** (`EchoCanceller3`) subtracts an adaptive, nonlinear
  estimate of what your speakers are playing from what your microphone heard. On
  music it is the single most destructive stage in the chain.

Each of these is replaced with a bare `ret` at its entry. That is safe here for a
reason worth stating: every one of them returns void, and none is the only writer
of state something downstream reads unconditionally. Returning early therefore
leaves the capture buffer exactly as it arrived.

The one that needed checking was AEC3. `EchoCanceller3::ProcessCapture` is also
what drains the render queue, so stubbing it means the queue fills up.
`RenderWriter::Insert` handles a full queue by discarding the frame — there is no
check that aborts — so the cost is bounded and memory does not grow. Had there
been a `RTC_CHECK` there, this would have had to be done at the configuration
level instead.

These sites are located by symbol only, with no signature fallback. That is a
deliberate exception to the rule elsewhere in the catalogue: the bodies are
large, heavily inlined and different in every build, so a prologue signature
specific enough to be safe would be too brittle to be worth carrying. Every build
seen so far ships a full `.symtab`; on one that did not, these would report
MISSING and, being non-critical, the rest of the patch would still apply.

Two of them changed signature between builds without changing behaviour —
`GainController2::Process` lost a leading `optional<float>`, and `MonoAgc` moved
from `rtc::ArrayView` to `webrtc::ArrayView` when the namespaces were merged. A
site's `symbols` list takes alternatives in order, which is all that was needed.

## Choosing what to apply

The catalogue is not applied wholesale. Sites carry a group, groups carry a
plain-language summary, and the summary is what the person at the keyboard is
actually choosing between — "turns off noise removal, which treats reverb tails
as noise to be deleted" rather than `NoiseSuppressorProcess_Bypass`.

Defaults follow one rule: on for anything that gets the signal through untouched,
off for anything that is a trade. That puts every group on except constant
bitrate, which spends bandwidth without improving what you hear. It also puts
echo cancellation's bypass on by default, which is right for the tool's purpose
and wrong for anyone on speakers, so that group carries a caveat line shown in
yellow beside it.

Each group also shows how many of its sites were located in this build —
counting a site the build does not need as covered, the same way `scan` prints
`n/a` rather than a gap. On the command line the same choice is `--groups
stereo,bitrate` or `--groups all`, and `stereocord groups` prints every summary
as text.

Whichever way the choice is made, the writing is the same code: the interface
and the command line both go through `src/apply.rs`, which loads the module,
restores from the backup if something has already patched it, builds the plan,
validates it against the bytes present, takes the backup, writes through a
temporary file and reads the result back. Two front ends with one implementation
is the only way "patched" cannot come to mean two things.

## Reading a module back

Locating sites answers a question about the tool — can the catalogue still find
its way around this build. It does not answer the question the person has, which
is what this module is currently doing to their audio. A site can be perfectly
locatable and simply not applied.

The obstacle is that a patched module hides its own evidence. Most signatures
key on the very instructions the patch overwrites, so scanning a patched file
reports two thirds of the catalogue as MISSING and can say almost nothing about
what was done to it. Earlier versions printed a paragraph explaining that this
was expected rather than a fault, which is an admission that the report was not
answering the question.

The way out is the backup. It is a stock copy of the same build, and patching
never changes the file's length — every edit is an overwrite in place — so an
offset resolved against the backup is valid in the patched file byte for byte.
Resolve there, read here. With a backup on record, a patched module is exactly
as legible as a stock one; without one, the readout says so rather than
pretending.

Each site is then read back through its own action. Fixed-byte sites compare
against both the patched value and the stock one. The `opus_encoder_ctl` locks
are recognised by their rewritten prologue (`push rbp; mov edx, imm32`) and the
immediate is read out of it, which is where the bitrate shown in the readout
comes from — the number actually in the file, not the number that was asked for.
The injected filters are recognised by their marker prefix. A RIP-relative
coefficient is followed to its target and the float compared.

Every one of those can also answer *neither*, and that third answer is load
bearing. A site that is neither stock nor patched means a signature landed
somewhere unintended, or a backup from a different build, or another tool
entirely — and reporting any of those as a confident yes or no is worse than
reporting nothing. The same applies upwards: rows built from several sites use a
three-valued combination, so a row is red only when something is known to be
off, and says "cannot tell" when it is merely unreadable. Treating unreadable as
unpatched would turn a fully patched install with no backup into a panel of red
warnings about things that are in fact fine.

Two places need more care than a straight combination. `HpCutoff_Inject` is
excused on builds where libopus cannot reach `hp_cutoff` at all — but only
because the application patch selects `kAudio`, so it counts as bypassed only
when that patch is actually applied, not merely when its site was found. The
`dc_reject` pair is the same shape: the function replaced or its coefficient
zeroed both count, and the inlined-build excuse counts only alongside the
coefficient actually being zero.

A file where nothing at all resolves is reported as unrecognised rather than as
stock. Zero matches means either that this is not Discord's voice module — a
path box invites pointing at the wrong file — or that it is a build so far ahead
of the catalogue that none of it applies. "Untouched" would be a confident
answer to a question that was never understood.

## Interaction with Discord's updater

Discord ships voice-module updates as binary deltas and verifies the SHA-256 of
the file it is about to patch. A patched module fails that check, which aborts
the entire host update — Discord goes on launching the old version and the
staged `app-` directory sits half-populated, which looks like a stalled
download. `scan` detects this and explains it. The fix is `restore`, let Discord
update, then `patch` again.

This also means only `discord_voice.node` is ever written. Replacing other files
in the module bundle, as the upstream script did, leaves the updater failing on
whichever file it checks next.
