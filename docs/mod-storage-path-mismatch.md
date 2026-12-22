# Build 42.23 mod_storage path mismatch — audit (2026-12-22)

For Claude Code. Documentation only; no code was changed for this report.
Ordered by Shinji after a live Steam Deck session in which the menus were
silent even though the mod was loaded and generating speech.

## Symptom

- Steam Deck, Project Zomboid **Build 42.23.0**, Zomboid Access **0.9.4**
  (installed from branch `linux-steamos-bridge`, commit `c289def`).
- The mod was enabled in `~/Zomboid/mods/default.txt` and loaded fine:
  `console.txt` shows `loading ZomboidAccess`.
- The "Starting Project Zomboid" announcement was heard, but no menu
  speech followed. The mod was in fact generating correct speech lines
  (Options tabs and items, character creation) — they were simply never
  spoken.

## Root cause (verified on the Deck)

Build 42.23 redirects a mod's `getFileWriter` output away from
`~/Zomboid/Lua/` into a per-mod storage folder:

```
~/Zomboid/mod_storage/zomboidaccess/ZomboidAccess_speech.txt   <- where the mod's speech actually lands
~/Zomboid/Lua/ZomboidAccess_speech.txt                          <- where the bridge watches
```

Evidence:

- `console.txt` deprecation warnings at load:
  - `mod ZomboidAccess calls getFileReader at .../ZA_0Core.lua:26; use getModStorage():reader(name) instead`
  - `mod ZomboidAccess calls getFileWriter at .../ZA_0Core.lua:183; use getModStorage():writer(name) or appender(name) instead`
- The speech file with correct, current lines was found at
  `~/Zomboid/mod_storage/zomboidaccess/ZomboidAccess_speech.txt`;
  no speech file existed under `~/Zomboid/Lua/`.
- Hard-linking `~/Zomboid/Lua/ZomboidAccess_speech.txt` to the
  mod_storage file restored speech immediately (Shinji reached
  character creation: Apocalypse mode, occupation/traits).
- On game close the bridge deletes `~/Zomboid/Lua/ZomboidAccess_speech.txt`
  (see below), which broke the hard link, so the next launch was
  silent again.

Whether `getFileReader` is redirected the same way as `getFileWriter`
was **not directly verified**; the deprecation warning names both, so
assume both until tested. Items depending on that assumption are marked
unverified in the table.

## Audit: every file exchanged between mod, bridge, watcher, installer

Line numbers are from `main` @ `8de8dad` unless noted; the mod Lua is
identical on `linux-steamos-bridge` for all files below except
`ZA_4Voices.lua` (small diff, same file name and reader call).
Bridge line numbers differ between branches (the Linux branch is
longer); both branches hard-code the same `Lua/` paths.

### Mod side (Lua, all via `getFileReader` / `getFileWriter`)

| File | Mod access | Bridge/other access | Build 42.23 reality | Status |
|---|---|---|---|---|
| `ZomboidAccess_speech.txt` | writes: `ZA_0Core.lua:128` (append), `:183` (fresh file each session) | bridge tails `Lua/ZomboidAccess_speech.txt` (`bridge/zomboid_access_bridge.py:39` on main, `:45` on linux-steamos-bridge; reset in `useZomboidFolder`, main `:438` / linux `:584`); bridge deletes it on game close (main `:526` / linux `:688-690`) | mod writes land in `mod_storage/zomboidaccess/` | **BROKEN** — verified live; the silent-menus bug |
| `ZomboidAccess_voices.txt` | reads: `ZA_4Voices.lua:26` (`V.file`, defined `:11`) | bridge writes `Lua/ZomboidAccess_voices.txt` (main `:40` / linux `:46`; write at linux `:347`); bridge deletes it on game close (same loop as above) | bridge writes to `Lua/` (verified: file exists there); mod read presumably redirected to `mod_storage/zomboidaccess/`, where the file does not exist | **BROKEN (presumed)** — voice list/settings in Options > Accessibility would read as "bridge not running". Not yet observed live; depends on the unverified reader redirect |
| `ZomboidAccess_options.txt` | reads `ZA_0Core.lua:41`, writes `:58` (name at `:38`) | nothing else reads it; bridge keeps voice settings itself | both sides are the mod, so read and write redirect together | **WORKING (presumed)** — self-consistent either way. No options file had been seen in either location yet, so persistence across restarts is unverified |
| `ZomboidAccess_dev.txt` | existence check `ZA_0Core.lua:26` (developer mode + log lines + test channel) | developer creates it by hand in `Lua/` per the comment at `ZA_0Core.lua:22` | if the reader redirects, a dev file placed in `Lua/` is never seen | **BROKEN (presumed)** for developers; players never have the file, so no player impact. Unverified |
| `ZomboidAccess_cmd.txt` | truncates `ZA_0Core.lua:224`, reads `:232` (test channel, only when dev mode is on) | test tools append lines to `Lua/ZomboidAccess_cmd.txt` per comment `ZA_0Core.lua:6` | mod side redirects to `mod_storage/zomboidaccess/`; tools still write to `Lua/` | **BROKEN (presumed)** for the developer test channel, same caveat as above. Unverified |

### Bridge / watcher / installer side (no game API, plain filesystem)

| File | Access | Status |
|---|---|---|
| `Lua/ZomboidAccess_speech.txt` | bridge tails it; deletes on game close (above) | **BROKEN** — wrong folder since 42.23; deletion also breaks any manual hard link/symlink workaround |
| `Lua/ZomboidAccess_voices.txt` | bridge writes it; deletes on game close. First-ever launch errored with `FileNotFoundError` because `~/Zomboid/Lua/` did not exist yet (bridge does not create the folder) | **BROKEN (presumed)** — mod cannot see it if reads redirect; plus the missing-folder first-launch error is verified |
| `options.ini` (game's own) | bridge reads `controllerButtonStyle=` (`bridge/zomboid_access_bridge.py:70-90` area; `OPTIONS_FILE` set in `useZomboidFolder`) | **WORKING** — game file, not mod storage; unaffected |
| `console.txt` | bridge references `CONSOLE_FILE` in `useZomboidFolder` | **WORKING** — game file; unaffected |
| `bridge.log` | bridge writes next to its own executable | **WORKING** |
| `ZomboidAccessBridge.lock` | bridge creates next to itself (linux `:566`) | **WORKING** |
| `~/Zomboid/mods/default.txt` | installer adds `mod = ZomboidAccess,` (`installer/install_linux.sh:171-173`, linux branch only) | **WORKING, with a caveat** — verified live that the installer's enablement was reset to empty by the game's first launch (`reset-mods-42_00.txt` mechanism), so a fresh install can come up with the mod disabled until re-enabled. Separate issue from the path mismatch, noted here because it bit in the same session |
| watcher (`zomboid_access_watcher.py`, generated by `installer/install_linux.sh:195ff`, linux branch only) | starts/stops the bridge; does not touch speech/voices files itself | **WORKING** — but it is the natural place to (re)create a symlink before each launch if that fix route is chosen |

## Current workaround on Shinji's Deck (not a fix)

```sh
ln -s ../mod_storage/zomboidaccess/ZomboidAccess_speech.txt \
      ~/Zomboid/Lua/ZomboidAccess_speech.txt
```

The bridge's delete-on-close then removes only the symlink, not the
real file. Still, the symlink itself is gone after one session, so
speech breaks again on the next launch unless something recreates the
link. At the time of writing this had not yet been re-verified across
a restart. The voices file has no workaround in place.

## Proper fix options for Claude Code

Pick one coherent route; the first two are the real candidates.

1. **Bridge follows the mod** (smallest change, no mod change):
   point `SPEECH_FILE` at `mod_storage/zomboidaccess/ZomboidAccess_speech.txt`
   and write `STATE_FILE` (voices) into the same folder, keeping a
   fallback to the old `Lua/` paths for older game builds. Also:
   create the target folder if missing (fixes the first-launch
   `FileNotFoundError`), and reconsider deleting the speech/voices
   files on close — with the bridge owning the real files, deletion is
   harmless, but it must never delete through a symlink a user placed.
2. **Mod uses `getModStorage()`** (what the game's deprecation warning
   asks for): migrate all five mod files to
   `getModStorage():reader(name)` / `writer(name)` / `appender(name)`,
   and point the bridge at `mod_storage/zomboidaccess/` as in option 1.
   This is the future-proof route if `getFileReader`/`getFileWriter`
   are removed, but touches more code and needs the append semantics
   of the speech file checked against `appender`.
3. **Installer/watcher maintains symlinks** (`Lua/` -> `mod_storage/`)
   for speech and voices, recreated before every launch, and the
   bridge stops deleting the speech file (or recreates the link after
   deleting). Works without code changes to mod or bridge paths, but
   fragile: Windows symlink permissions, and the bridge delete race.
   Not recommended except as a stopgap.

Whichever route: the dev/cmd test channel needs the same treatment
(dev flag and cmd file move to `mod_storage/zomboidaccess/`, or the
tools learn the new path), and the options file should be confirmed
to persist across restarts in its new home.

## Unverified items (test before relying on them)

- Whether `getFileReader` redirects to `mod_storage/` exactly like
  `getFileWriter` (assumed yes from the paired deprecation warnings).
  This decides the voices/dev/cmd rows above.
- Whether the mod_storage folder name is always the lower-cased mod id
  (`zomboidaccess`) on Windows too, and with `-cachedir` in play.
- Options-file persistence across restarts under 42.23.
- The symlink workaround across a full restart cycle.
