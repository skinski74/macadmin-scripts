# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

`macadmin-scripts` — a small, unpackaged collection of standalone scripts for
macOS administrators, originally by Greg Neagle (author of Munki). There is no
build system, no package manifest, no test suite, and no CI. Each script at the
top level is an independent tool that is run directly from a checkout.

Licensed Apache 2.0 (`LICENSE.md`). Copyright headers say "Copyright 2017 Greg
Neagle" — keep them intact when editing existing files.

## Repository layout

```
installinstallmacos.py        Main tool: build an "Install macOS" app on a disk image
createbootvolfromautonbi.py   Make a bootable external volume from autonbi output (unmaintained)
make_firmwareupdater_pkg.sh   Extract a standalone firmware updater pkg from High Sierra (broken)
docs/installinstallmacos.md   Options reference + annotated example run
docs/createbootvolfromautonbi.md
README.md                     User-facing overview and troubleshooting notes
```

`.gitignore` excludes `*.dmg`, `*.sparseimage`, `content/` (the download cache
created by a run), and `.pyc`/`.pyo`. Never commit downloaded Apple payloads or
disk images.

## Critical environment constraint

**These scripts only run on macOS, as root, and cannot be executed or
meaningfully tested in this container (Linux).** They shell out to
`/usr/bin/hdiutil`, `/usr/sbin/installer`, `/usr/bin/ditto`, `/usr/sbin/bless`,
`/usr/bin/pkgutil`, `/usr/bin/pkgbuild`, and `/usr/bin/curl`, and read Apple
private-framework plists.

Practical consequence: changes here are verified by **reading and reasoning**,
plus at most a syntax check. Do not claim a change was tested at runtime.
Useful non-macOS checks:

```sh
python3 -m py_compile installinstallmacos.py   # syntax only; the module imports `xattr`
sh -n make_firmwareupdater_pkg.sh
```

`createbootvolfromautonbi.py` is **Python 2 only** (`print >> sys.stderr`,
`except Exception, err`, `import urlparse`), so `py_compile` under Python 3 will
fail on it by design. That is not a bug to fix unless explicitly asked.

## installinstallmacos.py — the tool that matters

The only actively maintained script. Shebang is `#!/usr/bin/python` (Apple's
system Python 2.7 on older macOS), but the source is written with Python 2/3
compatibility shims so it also runs under Python 3.

### End-to-end flow (`main()`, `installinstallmacos.py:478`)

1. Refuse to run unless `os.getuid() == 0`.
2. Pick a softwareupdate catalog URL, in precedence order:
   `--catalogurl` > `--seedprogram` > `get_default_catalog()`.
3. `download_and_parse_sucatalog()` — fetch the catalog (gzip-aware) and parse
   it as a plist.
4. `os_installer_product_info()` — for every product whose
   `ExtendedMetaInfo.InstallAssistantPackageIdentifiers` exists
   (`find_mac_os_installers()`), fetch its ServerMetadata (`.smd`) and English
   `.dist` file and merge the extracted title/version/BUILD/PostDate.
5. Print a numbered menu and read a choice on stdin (interactive — there is no
   non-interactive selection flag).
6. `replicate_product()` — curl every package URL into the working dir.
7. Create a 16 GB HFS+ **sparse** image named
   `Install_macOS_<version>-<build>.sparseimage`, mount it, and run
   `/usr/sbin/installer -pkg <dist> -target <mountpoint>`.
8. If the catalog came from a seed program, stamp a `SeedProgram` xattr on the
   resulting app.
9. Default output is a read-only compressed `.dmg` containing just the app; the
   sparseimage is then deleted. `--raw` keeps the sparseimage instead.

### Compatibility shims — match these when adding code

- `get_input()` wraps `raw_input`/`input`.
- `read_plist()` / `read_plist_from_string()` wrap `plistlib.load(s)` vs the
  Python 2 `readPlist(FromString)` spelling, selecting via `AttributeError`.
- `from __future__ import absolute_import, division, print_function,
  unicode_literals` at the top; always use the `print(..., file=sys.stderr)`
  form for errors.
- The `urlsplit` import is wrapped in try/except — note the two branches are
  **swapped relative to their comments** (`urllib.parse` is Python 3), which is
  harmless but don't "fix" the comment as if it were a behavior change.

### Key constants and external dependencies

- `DEFAULT_SUCATALOGS` maps Darwin **major** version → catalog URL, currently
  only `'17'`, `'18'`, `'19'` (High Sierra / Mojave / Catalina). On Big Sur
  (Darwin 20) and later, `get_default_catalog()` returns `None` and the script
  exits with "Could not find a default catalog url" unless `--catalogurl` or
  `--seedprogram` is given. Adding a key here is the fix for a newer OS.
- `SEED_CATALOGS_PLIST` points inside
  `/System/Library/PrivateFrameworks/Seeding.framework`. All three readers of it
  (`get_seeding_program`, `get_seed_catalog`, `get_seeding_programs`) swallow
  `OSError/IOError/ExpatError/AttributeError/KeyError`, print to stderr, and
  return `''` — this keeps `--help` working on machines without the framework.
  Note `get_seeding_programs()` returns `''` on failure, so the `', '.join(...)`
  in the `--help` text degrades to an empty string rather than raising.
- Third-party import: **`xattr`** (used only to set the `SeedProgram`
  attribute). It ships with Apple's system Python; under a non-Apple Python it
  must be installed separately. Everything else is stdlib + subprocess.

### Deliberate oddities — do not "clean up" without asking

- `install_product()` sets `os.environ["CM_BUILD"] = "CM_BUILD"` to make
  Apple's Installer bypass eligibility checks for machine-specific builds.
- The same function contains a `ditto` workaround for an Apple postinstall bug
  that writes to `<target>Applications` (no separator) instead of
  `<target>/Applications`, with a loud banner telling users to file feedback.
- `parse_dist()` handles `auxinfo` keys either directly or nested inside a
  `dict` element — the nested form was added for the Big Sur beta installer
  (commit `409ea6c`) and is required for modern catalogs.
- Sparse image is fixed at `-size 16g`; this was bumped over time (9 GB → 16 GB)
  as installers grew. If installers outgrow it again, this is the knob.
- Error handling style is `print(err, file=sys.stderr)` followed by `exit(-1)`,
  not exceptions propagating. `ReplicationError` is the one custom exception.

### Known user-facing gotchas (documented in README.md)

- Apple's installer runs the real InstallationCheck/VolumeCheck scripts, so you
  can only build an installer for a build that the **current hardware**
  supports. Forked builds have 4-digit build numbers. VMs happen to pass the
  checks.
- Needs ~2× (or ~3× with compression) the installer's size in free space.
- Under Catalina and later, TCC blocks operation from `~/Desktop`,
  `~/Documents`, `~/Downloads`; recommend `/Users/Shared`.
- `/var/log/install.log` is the place to look when `/usr/sbin/installer` fails.
- Graham Pugh maintains a much more featureful fork:
  https://github.com/grahampugh/macadmin-scripts

## The other two scripts

`createbootvolfromautonbi.py` — copies `NetInstall.dmg`, `PlatformSupport.plist`,
`booter` → `boot.efi` (twice), and the prelinked kernel out of an autonbi `.nbi`
onto a target volume, rewrites `com.apple.Boot.plist` to prepend
`container-dmg=file:///NetInstall.dmg` to the existing `root-dmg=` kernel flags,
then `bless`es the volume. Untested since before 10.14; upstream has no plans to
update it. Its `mountdmg`/`unmountdmg` are a Python-2 copy of the pair in
`installinstallmacos.py` — the duplication is intentional (standalone scripts).

`make_firmwareupdater_pkg.sh` — mounts `InstallESD.dmg` from an
`/Applications/Install macOS High Sierra*.app`, expands `FirmwareUpdate.pkg`,
and repackages its `postinstall_actions/update` script plus `Tools/` as a
`--nopayload` pkg. Known broken by later High Sierra changes; upstream will not
fix it. Hardcodes `IDENTIFIER="com.foo.FirmwareUpdateStandalone"` and
`VERSION=1.0`.

## Conventions

- Python: PEP 8, 4-space indent, 79-column soft limit, `'''docstrings'''` in
  single quotes, single-quoted strings, `%`-formatting (no f-strings — Python 2
  must still parse the file).
- Absolute paths for every external binary (`/usr/bin/hdiutil`, not `hdiutil`)
  — the scripts run as root and must not depend on `$PATH`.
- Scripts are executable (`chmod +x`); preserve the mode bit on new scripts.
- Keep tools self-contained. There is no shared module, and adding one would
  break the "download a single script" usage pattern.
- Docs live in two places and can drift: `README.md` (narrative/troubleshooting)
  and `docs/<script>.md` (options + example output). When changing a CLI flag,
  update both.

## Git workflow in this environment

- Work on the branch named in the session instructions; create it if missing.
- Push with `git push -u origin <branch>`; retry with backoff on network errors.
- Do not open a pull request unless explicitly asked.
- Upstream history is small and merge-based (PRs from contributors); commit
  messages are short imperative one-liners, e.g. "Properly parse sucatalogs for
  Big Sur beta installer".
