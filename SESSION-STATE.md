# Session state — Elan 04f3:0c3d fingerprint fix

**Saved:** 2026-11-17
**Project:** `~/Work/libfprint-elanpress-0c3d`
**Repo:** https://github.com/iverlaek/libfprint-elanpress-0c3d

## Status

Done for now. The reader works on this machine; the fix is published and
proposed upstream. One follow-up is waiting on someone else's PR.

## What works locally

- `04f3:0c3d` (FeinTech FPS00201) is a **press** sensor. It now runs on the
  `elanpress` driver with a per-device touch threshold (`600` via the id
  table's `driver_data`, others stay `1200`).
- Installed package: `libfprint-git 1:1.94.100.r10.g6f9479c-7` (pkgrel 7).
- Enrollment completes all 24 stages; `fprintd-verify` returns `verify-match`.
- PAM wired for sudo, polkit and the lock screen (lid-closed gate included).
- `sudo` authenticates by fingerprint with no password.

## Published artifacts

| What | Where | State |
|---|---|---|
| Own repo | https://github.com/iverlaek/libfprint-elanpress-0c3d | public, `main` @ `00f0d3f` |
| Driver PR | https://github.com/filip-rs/libfprint/pull/14 | OPEN, MERGEABLE, awaiting review |
| Omarchy announcement | https://github.com/omacom/omarchy-pkgs/pull/2329#issuecomment-6941626207 | posted |
| Staged Omarchy branch | `iverlaek/omarchy-pkgs:libfprint-git-elan-0c3d` | pushed `5aeb5751`, build-verified, `pkgrel 7` |

## Pending

1. **Omarchy follow-up PR** — blocked on `omacom/omarchy-pkgs#2329`
   (ha-anzu, OPEN, BLOCKED awaiting maintainer; `master` has no
   `elanpress.patch` yet). When #2329 merges:
   - fetch `master`
   - rebase `libfprint-git-elan-0c3d` onto `master` (same 2-file diff:
     `elanpress-0c3d.patch` + PKGBUILD → `pkgrel 7`)
   - push to the fork, open the PR to `omacom/omarchy-pkgs`
   - Decision already made: **wait**, do not open a duplicate combined PR.
2. **PR #14 review** — maintainer (filip-rs, 2026-11-27) asked for
   `G_MESSAGES_DEBUG=all` poll lines at 1200, confirmation of test commit, and
   commit message updated to current code (12 stages, 12 match pairs, 12%
   min-coverage gate; no 85% accept gate).
   - 2026-12-17 retest on this machine (current upstream elanpress, ID-only,
     threshold 1200): settled press ~36–41% coverage / ~1040–1090 mean delta;
     enrollment completed 12/12 stages. Log: `/tmp/elanpress-1200.log`.
   - Conclusion: on current upstream code the 600 threshold is **not needed**;
     PR should be simplified to ID move only + corrected commit message.
   - The 600-threshold patch in this repo remains correct for Omarchy's older
     `elanpress.patch` base (85% accept gate).

## Key local files

- `~/Work/libfprint-elanpress-0c3d/` — the published repo
  (`elanpress-0c3d.patch`, `elanpress.patch`,
  `focaltech_moc-add-pid-0xA97A.patch`, `PKGBUILD`, `pam-fingerprint.sh`,
  `README.md`).
- `/tmp/opencode/libfprint-elanpress/` — clone of `filip-rs/libfprint`,
  branch `elanpress-0c3d` (upstream PR content). `/tmp` is wiped on reboot;
  the change is safe in PR #14.
- `/tmp/opencode/omarchy-pkgs/` — clone of the Omarchy fork with the staged
  branch. Also safe on the fork.

## Tokens

- All tokens pasted earlier in the session were revoked.
- One fresh `repo`-scoped classic token was in use at save time — **delete it
  when finished** (https://github.com/settings/tokens).

## How to resume

- This work is **self-contained in this repo** (patches, `PKGBUILD`, PAM script,
  and the PR links above). It has **no dedicated OpenCode session** — start a
  fresh session here when you pick it up again.
- In the TUI: **Ctrl+X** then **L**, or run `/sessions`; **Ctrl+O** lists recent
  sessions and projects together.
