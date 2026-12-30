# Changelog

Fork releases of Kero. Upstream's changelog stays in `CHANGELOG.md`.

## 2026.12.1

This release brings in upstream's changes from 2026-11-25 to 2026-12-15
(75 commits).

- Turn an environment entry off in Settings without removing it: it stays
  in `env-disabled` and is left out of new panes until switched back on.
- Drag a Changes row into a pane to type its path, as a Files row does.
- `kero --help` lists the flags its commands already took: `--json` on
  `new`, `split`, `wait`, `resume` and `hosts ls`, `-t/--timeout` on `new`
  and `split`, and `-f/--focus` on `split`.
- Pi has its own icon in the sidebar, and `kero history` reads Pi's
  conversation titles.
- Installing the command line tool from Settings shows its result in the
  Settings window and refreshes the status when it finishes.
- In a narrow sidebar, a session's branch gives way so its time and status
  stay in the row.
- While the quick terminal has focus, main-window actions are unavailable
  in menus and shortcuts, and Close / Close Session hide it without
  ending its shell.
- Fixes: reverting a renamed file puts it back under its old name instead
  of removing it; worktrees reached through a symlink keep the
  repository's common directory; repository paths ending in a space work;
  a split, restart or close racing another no longer leaves a pane
  without a place or a shell running unseen; a pane that did not come
  back is kept when the session's last live pane closes; conversations,
  saved state and backups that could not be read are not overwritten; a
  git command that outlives its deadline no longer holds its caller; a
  zombie leader is not taken for the pane's foreground program; on
  Windows the home folder is protected in any letter case.
- Many failures that used to read as "kerod is not running", "no git
  repository" or nothing at all now say what failed: a kerod that is
  there but cannot be asked, an install whose kerod did not stop, a git
  status or merge-base that could not be read, a configuration file that
  cannot be read, and more.
- No macOS app and no macOS server checks in this release: GitHub's hosted
  macOS runners could not be acquired. Linux and Windows builds, and the
  server packages for macOS and the other platforms, are included. The
  Homebrew cask stays at 2026.11.9 until a release with the macOS DMGs.

## 2026.11.9

- The Homebrew cask in `tiramission/homebrew-casks` now follows each
  published release: its version and both DMG checksums are updated by the
  Release workflow.
- The macOS server packages are checked on macOS again, on Apple Silicon
  and on Intel through Rosetta, instead of only being cross-built.

## 2026.11.8

- The macOS app is built and published again from the Release workflow.
  This fork has no Developer ID certificate, so it is signed ad hoc:
  Gatekeeper warns when it is opened on another Mac, and it is not
  notarized. The server packages for macOS and the other platforms are
  unchanged.
- The app and server builds are checked together, as before, and the
  release still publishes itself from `CHANGELOG.fork.md` once they pass.

## 2026.11.7

- Files also hides Windows-hidden entries when its kerod is still an older
  build that doesn't send the hidden attribute: on this machine, Files
  reads the attribute itself, so an update takes effect before the daemon
  restarts.
- Its eye button lists the open folders again, so a file hidden or shown
  while the tree is open is filtered as it is now, not as it was when the
  folder was first listed.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.6

- Releases publish themselves: once the builds, tests and asset check of
  a tag pass, the Release workflow takes the notes from the version's
  section of `CHANGELOG.fork.md` and publishes the draft. A failed run
  leaves its draft for a rerun or the Publish release workflow.
- Files also hides entries that Windows' hidden file attribute hides, not
  only dotfiles, when its eye button hides hidden entries. `fs.list` marks
  them so a host's files keep their Windows hidden state.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.5

- Files has an eye button in its header: it hides dotfiles and shows them
  again, and remembers the choice. It starts showing them, as Files has.
- A diff of a file under a Windows symbolic link or junction opens again.
  Reading a path no longer resolves its way out of the worktree, and a
  working file that Windows cannot read through the link falls back to the
  git patch; writes still refuse paths that lead outside the worktree.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.4

- Fix the platform probe of a Windows host over SSH: PowerShell now prints
  its OS and architecture as the two lines the probe reads, so installing
  with **Download on This Computer** works on Windows too.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.3

- Fix installing or updating a host over SSH when OpenSSH prints its
  known-host warning: the warning is no longer read as the host's platform,
  and no longer becomes part of a temporary path.
- `kero hosts ls` shows each host's **Local Download** state, and
  `kero hosts add --local-download` sets it.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.2

- Add **Settings › Hosts › Download on This Computer** (`local-download`):
  the app downloads a release here, verifies its signature and SHA-256, sends
  it to the host over SSH or WSL, and installs it with a `file://` mirror. A
  host that cannot reach GitHub can now be installed and updated. Off by
  default.
- `kero hosts install` and `kero -H <host> daemon update` follow the same
  setting, so the app and the command line install the same way.
- The macOS app remains omitted while GitHub's macOS runners are congested;
  the server packages for macOS and the other platforms are included.

## 2026.11.1

- First release from this fork under the `YYYY.MM.N` version rule, with the
  same features as upstream 2.1.36.
- The app and the server update from this repository's releases and verify
  them with the fork's own signing key.
- The server install scripts download from this fork's releases.
- No macOS app in this release: GitHub's macOS runners are congested. Linux
  and Windows builds, and the server packages for every platform, are
  included.
