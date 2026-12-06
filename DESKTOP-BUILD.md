# Desktop sources and checks

Keep these sibling checkouts together: `shojiwm`, `xwayland-satellite`, and
`shojiwm-config`. All three have their own `.git`; local history and configuration
changes do not require an older task folder. Remotes point to the published forks.
The compositor's Cargo.lock pins the reviewed satellite commit; ordinary builds
use that exact Git dependency, not an uncommitted sibling path override.

From `shojiwm` run:

```sh
python3 tools/desktop.py build
python3 tools/desktop.py wm-test
python3 tools/desktop.py satellite-test
python3 tools/desktop.py config-check
# Or run all four in order:
python3 tools/desktop.py all
```

Use system Cargo/Rust (validated with 1.93.1), Node.js 22, npm, Python 3,
C/C++ build tools, pkg-config, and the development libraries required by the
upstream README/Nix flake. The multiline dependency tables are formatted for
system Cargo without changing dependency versions. Cargo commands use checked-in
lockfiles. `npm ci` uses package-lock.json. Network access is needed for uncached
locked dependencies and the versioned rusty_v8 release selected by its build.rs.
No dated compiler, V8 archive, old build target or installed SDK is required.

Outputs go only to each source repo's ignored `target/` or `node_modules/`.
Cargo's ordinary dependency cache is `$HOME/.cargo`; optional
`DESKTOP_CARGO_HOME` may select another non-task cache. Set `DESKTOP_BUILD_JOBS`
to change the default 8 build jobs. `DESKTOP_V8_ARCHIVE` is an optional explicit
V8 release archive override; no historical path is assumed.

`config-check` points only the settings checkout's ignored SDK symlink at the
sibling SDK. It does not change `~/.config/shojiwm`, `/usr/lib/shojiwm` or the live
SDK. The deployment package.json continues to describe its installed SDK.
Rust tests get private runtime directories; satellite integration tests start
only their own Xwayland. Optional visual shell tests additionally need Xvfb,
xdotool, Quickshell, ffmpeg and the test helper described in the config README.
These commands never install a compositor, reload a config, restart a session,
or push a branch. Build outputs can be regenerated; they are not source backups.

Optional proof that old task folders are unnecessary (after the initial fetch/
build fills the ordinary caches):

```sh
python3 tools/desktop.py git-check
python3 tools/desktop.py isolated
```

The latter needs bubblewrap. It repeats all checks offline with old date folders,
the former Claude build location, old source clone, and installed SDK masked only
inside a child mount namespace. It also gives Xwayland a private `/tmp` and
network namespace. The host directories and running compositor are untouched.
`DESKTOP_OFFLINE=1` can also be used for ordinary commands after dependencies are
cached. The optional GUI suite is not included: it needs the additional system
tools listed in the configuration repo's tools/README.md.

Satellite integration cases run once each in fresh processes and private runtime
directories, avoiding shared process-global test state. Failures stop the command;
the runner does not hide failures with automatic retries.

Known test limitation: existing satellite clipboard event-wait tests may fail
intermittently at the pinned source revision. Commands report failures directly;
this build setup does not claim to fix clipboard behavior or retry until success.

## Deployed binaries (gebuntu)

### Reproduction matrix

- **shoji_wm** (compositor)
  - Installed at: `/usr/bin/shoji_wm`
  - sha256: `3e910ea332459f770544c8196615cd3356193c074a0fda5986b4cb8ffc6f581f`
  - Source: gentianster/ShojiWM `272b0c757510997ec107c9c2e23bd33ef8f81b71`
    (`sync/upstream-2026-12`; upstream `bea4dev/ShojiWM` `d5aa1bd` sync + satellite pin `2e0ffed`)
  - Deployed: 2026-12-06 (paired with `/usr/lib/shojiwm` SDK & `tools/decoration-runtime.ts`; pending next session login for live compositor verification).
  - Built on gebuntu with system cargo/rustc 1.93.1 and `libdisplay-info-dev` 0.3.0-1.
- **xwayland-satellite** (build-time dependency of the compositor)
  - Pinned in `Cargo.lock` to gentianster/xwayland-satellite
    `2e0ffed59b1f45ce642bb0078386f83afff9bfb8` (version 0.8.3; upstream `Supreeeme/xwayland-satellite` `6f6b617` sync).
  - Builds use this lockfile pin. Known limitation: `tools/desktop.py satellite-test`
    exercises the sibling `xwayland-satellite` checkout
    (`SATELLITE = ROOT / "xwayland-satellite"`), not the pinned revision, so its
    results do not cover the pin. This is a known gap; this change does not alter
    desktop.py.
- **xdg-desktop-portal-shojiwm** (portal backend)
  - Installed at: `/usr/bin/xdg-desktop-portal-shojiwm`
  - sha256: `747a179cbcc7b7edc0e8c53f149d620b015b9618221b2c10584ffc5f7b534f3b`
  - Source: gentianster/ShojiWM `272b0c757510997ec107c9c2e23bd33ef8f81b71`
    (`sync/upstream-2026-12`; includes Screenshot portal + merged searchable picker UI).
  - Deployed: 2026-12-06 (alongside `/usr/share/xdg-desktop-portal/portals/shojiwm.portal` advertising `ScreenCast;Screenshot`).

### Deploy convention for /usr/bin/shoji_wm

- Stage the new binary, verify its sha256, then atomically rename it into place
  with `mv -T` (a running session keeps the old inode).
- Keep the replaced binary as `/usr/bin/.shoji_wm.before-<name>`.
- Current backups on gebuntu:
  - `/usr/bin/.shoji_wm.before-upstream-sync-20261206` (sha256 `4499b4ea62ba232b88326057c5001f00ce262b75d91cb75de7cfb78bae009a5f`)
  - `/usr/bin/.xdg-desktop-portal-shojiwm.before-upstream-sync-20261206` (sha256 `b948936d8e8e89bd8d4181f070f7142bcb9c39cc4280e052fa193fb880a375dd`)
  - `/usr/lib/.shojiwm.before-upstream-sync-20261206`
  - `/usr/share/xdg-desktop-portal/portals/.shojiwm.portal.before-upstream-sync-20261206`
  - Older backups: `.before-overlay-autoclear-20261127`, `.before-perf-opt-20261121`,
    `.before-session-lock-fix-20261107` (sha256 `46f6dba6b2a8696b0b182ef96e21043cb2a3e30de75715ff53b3c37c642270cd`),
    `.before-satellite-pin-20261107`, `.before-integration-20261107`,
    `.before-rebuild-20261107`, `.before-numlock`, `.before-fullscreen-fix`,
    `.before-bookmark-position-fix`, and `.xdg-desktop-portal-shojiwm.before-preview-fix-20261110`.

### Standing rule

- Every deploy updates this section in the same change: source revision, sha256,
  and date are recorded at deploy time, for the portal as well. This rule exists
  because the portal's October deploy went unrecorded.
