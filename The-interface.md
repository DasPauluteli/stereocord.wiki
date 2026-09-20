# The interface

Running `stereocord` with no arguments opens a terminal interface. Anything with
a command after it — `scan`, `patch`, `restore` — behaves as a plain
command-line tool and draws nothing.

The interface is [ratatui](https://ratatui.rs) over crossterm. It is the only
dependency in the project, and nothing that reads or writes a module goes
through it: ELF parsing, signature matching, MD5 and the patch pipeline are all
in the repository and depend on nothing.

## Choose a client

Every Discord channel the tool knows about — Stable, PTB, Canary, Development —
listed whether or not it is installed. The ones that are not are greyed out and
the cursor skips them, because "Canary: not installed" answers the question and
a list that silently omits it does not.

An install with no voice module is shown with which of the two reasons it is,
because they need opposite things. A module Discord has not downloaded yet needs
the client launching once, and that row stays greyed out. A module that was
*removed* will never come back on its own — the updater still has it recorded as
installed — so that row is selectable even though there is nothing to read
there, because the way out of that state is on its manage screen.

The last entry takes a path. Custom clients ship Discord's own voice module, so
patching one is the same operation, and the path box exists for them. Tab
completes, `~` expands, and a path longer than the box scrolls so that the end
stays visible. A backup is kept for such a module like any other, filed under a
digest of its path rather than under a channel and version it does not have. If
the path turns out to be a module already on the list, that row is used instead,
so it does not end up with two backups.

## What the module is doing

A dozen lines in plain words: true stereo, sample rate, bitrate, encoder mode
and coding mode, the low cut and the high cut, whether automatic gain, noise
removal and echo cancellation are still in the path, and whether constant
bitrate is forced. Green means the signal gets through, red means Discord is
still changing it, amber means it works with a catch, and a grey dot means the
file does not say. The arrow keys move through the lines and the pane beside it
explains whichever one is highlighted, in sentences that assume no knowledge of
Opus.

Two of those deserve their amber. **True stereo** separates "working" from
"working, but can collapse mid-call": a client missing only the network
adaptor's override starts every call in stereo and drops to one channel the
first time the uplink estimate dips, and does not come back — which sounds like
the patch wearing off rather than like a setting. **Encoder mode** separates
music mode from music mode whose settings the validator can still reject.

How those lines are derived, and why "cannot tell" is a first-class answer
rather than a failure, is on
[How it works](How-it-works#reading-a-module-back).

Reading a 120 MB module means hashing it, parsing fifty thousand symbols and
matching thirty-seven signatures, twice when there is a backup to resolve
against as well. That runs on its own thread with a spinner rather than between
two frames: a terminal that has stopped responding is indistinguishable from one
that has crashed.

## Patching

The groups as checkboxes, with the summary and any caveat beside them and a
count of how many of each group's changes exist in this build. `space` toggles,
`a`/`n`/`d` select all, none or the recommended defaults, and the left and right
arrows move the bitrate through its stops.

Opening a module that is already patched starts the checkboxes from what it
already has rather than from the defaults, and reads the locked bitrate back out
of the file — so re-patching after a Discord update keeps the choices made last
time instead of quietly reverting them. The screen says when it has done that.

Applying stops at a dialog naming the file. If Discord is running, or if a site
that decides mono versus stereo could not be located, the dialog says so and
defaults to *Cancel*: a partial patch is how you get a client that negotiates
stereo and still sends one channel, so going ahead has to be deliberate.

## Managing what is on disk

Three things, each behind a dialog that names the file it will touch, each
defaulting to *Cancel* when it is destructive:

- **Restore the original.** The untouched copy back over the patched one. Also
  what to do before letting Discord update — it checks the module's hash before
  applying a delta, and a patched file makes the update fail silently.
- **Delete the backup.** Frees the space and makes that install unrestorable.
- **Reinstall the voice module.** The way out when a module was patched by
  something that kept no backup, or when an update is wedged. Only offered for a
  real Discord install: a custom client has no updater behind it, so deleting
  its module would delete it for good.

  This removes two things, and both are necessary. The whole
  `discord_voice-<n>` directory goes, because that is the unit Discord's updater
  installs and one left behind with a file missing reads to Discord as a
  complete install. And `installer.db` goes with it, because the updater keeps
  its record of what is installed there and **trusts that record without
  checking the files exist**. Remove only the directory and the next launch logs

  ```text
  Updater received command 12: InstallModule { name: "discord_voice" }
  Install of module discord_voice finished successfully.
  ```

  having downloaded nothing. Voice then stays broken and the client reports the
  installation as corrupt, because the module it was told exists cannot be
  loaded — and every restart reaches the same conclusion.

  Clearing the record makes the updater treat every module as not installed and
  fetch them again on the next start. The database holds an install id and the
  version and file manifests of what is installed, and nothing else; logins,
  servers, settings and cache are in sibling files and are not touched. A copy
  of it is kept under `~/.local/state/stereocord/backups/`.

  Launching still works with the database gone. The launcher script runs
  `$XDG_CONFIG_HOME/<channel>/<Exe>` — a symlink into the `app-<version>`
  directory — and only falls back to the bootstrap downloader when *that* is
  missing. It never reads the database to decide what to start.

Anything that cannot apply is greyed out with the reason in the pane beside it,
rather than hidden.

## Details

The terminal is put back by a panic hook as well as on the way out. A panic
inside the alternate screen would otherwise leave raw mode on with no echo,
which looks like the machine has locked up rather than like a crash.

Without a terminal — a pipe, a script, CI — running with no arguments says so
and points at `scan` instead of hanging on a keypress that will never arrive.
