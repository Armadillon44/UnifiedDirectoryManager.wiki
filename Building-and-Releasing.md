# Building & Releasing

## Prerequisites

- **.NET 10 SDK** and the **.NET 10 Windows Desktop runtime**. `app/global.json` pins SDK `10.0.100` with
  `rollForward: latestFeature`, so a newer 10.0.x SDK is fine and a 9.x one isn't.
- Windows (WPF target `net10.0-windows`).
- **PowerShell 7 (`pwsh`)** to run the build scripts and the test suites.

## Repo layout

```
app/
  src/UnifiedDirectoryManager/     the WPF app (Models / Services / ViewModels / Views / Native)
  build/publish.ps1                self-contained single-file publish for both architectures
  build/build-installer.ps1        optional MSI build (WiX v5)
  build/installer/                 Product.wxs + notice.rtf, the WiX sources
  build/test-*.ps1                 the ten test suites (below)
  test/UnifiedDirectoryManager.TestSupport/   test doubles; builds into debug\ alongside the app
  global.json                      the SDK pin
  nuget.config
  UnifiedDirectoryManager.sln
  dist/                            publish and MSI output (git-ignored)
  README.md                        the in-app user guide (embedded via Help ▸ View README)
  PORT-NOTES.md                    .NET 10 retarget notes
docs/                              the plan documents — locked decisions and the reasons behind them
archive/1.2.0/                     a copy of the source tree as of 1.2.0
debug/                             Debug build output (git-ignored)
README.md                          repo landing page
```

The plan documents under `docs/` are worth reading before changing behaviour: they record what was
deliberately **not** built and why, which is usually the part that isn't obvious from the code.

## Build & run

```powershell
cd app
dotnet build src/UnifiedDirectoryManager/UnifiedDirectoryManager.csproj -c Release   # compile
dotnet run  --project src/UnifiedDirectoryManager                                    # run from source
```

Debug builds land in a top-level `./debug/` folder at the **repo root** (a short, easy-to-launch path, and
the path four of the test suites load the assembly from). Release, publish and installer builds are
unaffected by that redirect.

### WPF build gotchas

- If a build throws a `wpftmp` `CS2001`/`CS1504` (`.g.cs` not found / file locked), run
  `dotnet build-server shutdown` then rebuild (add `-nodeReuse:false`). Build-server nodes / the C# Dev Kit
  can hold `obj/` files. Cleaning `obj/` + `bin/` also helps.
- **The app locks its output while running.** A `dotnet build` with the app open compiles fine but **can't
  overwrite** `debug\UnifiedDirectoryManager.dll` / `.exe` — you'd keep running the old code. **Close the
  app before building for deploy**, then verify the deployed binary is fresh.

## Continuous integration

[`.github/workflows/build-and-test.yml`](../blob/master/.github/workflows/build-and-test.yml) builds the app
and runs **every suite** on each push and pull request, on `windows-latest`. It also fails the build on any
compiler warning (`-warnaserror`) and on any vulnerable NuGet package.

It exists because the suites are scripts somebody has to remember to run, and every defect this project has
shipped and later fixed was a *silent* one — an operation that reported success without doing the work.
That is precisely the class a forgotten suite fails to catch.

Windows is not a preference here: the app targets `net10.0-windows`, and four suites render real WPF windows
off-screen.

## Test suites

Ten PowerShell suites live in `app/build/`. They are plain `pwsh` scripts, not a test framework: each prints
`PASS` / `FAIL` per check, ends with `pass=<n> fail=<n>`, and **exits 1** if anything failed.

| Suite | Checks | What it covers |
|---|---|---|
| `test-hostscript.ps1` | 247 | The Exchange PowerShell host script embedded in `ExchangeService.cs` — extracts the literal, parses it, and unit-tests the recipient projection, the create splat, and the distribution-group write path against stubs |
| `test-favorites.ps1` | 86 | Pinned favourites: per-domain scoping, de-duplication, ordering, the settings round trip through `SettingsStore`, tree-row flags and glyphs |
| `test-paste-parser.ps1` | 69 | `PastedMemberParser` — cleaning, shape detection, splitting one line into several people, the ladder and the rung rules, candidate labels |
| `test-tabselection.ps1` | 12 | Reproduces the detail pane's `CompositeCollection` tab strip off-screen: the blank-pane selection bug, and that a `ContentTemplate` on the strip blanks a fixed tab |
| `test-search-dialog.ps1` | 11 | Loads the Advanced Search dialog off-screen: the saved-search **Pin** button renders and is labelled, stays disabled until a search is selected, pins and unpins on a real click with its label following, and is **collapsed** — not merely disabled — when there is no domain to pin against |
| `test-paste-dialog.ps1` | 7 | Loads the paste dialog off-screen and checks the review grid binds and that an unsettled grid can't be committed |
| `test-user-attributes.ps1` | 40 | `UserAttributeBuilder` and the three creation paths — mostly about what does **not** get written: a blank field must not write an empty attribute, what is typed beats a template default, and an employee ID is never inherited by a copy or baked into a template |
| `test-editpane-race.ps1` | 21 | The edit pane's overlapping-load race, driven for real: two loads resolving out of order must not let a Save write one object's values onto another. Uses `FakeDirectoryService`, which **parks a load until the test releases it** |
| `test-drain.ps1` | 19 | `PageDrain` — the paging loop behind every "read the whole list" call. Returns every page, never drops the last, refuses to truncate at its cap, and cannot spin on a repeated continuation link |
| `test-silent-failures.ps1` | 28 | The 2.3.2 silent-failure rules: a cancelled scenario is not a success, and the structural remainder of the edit-pane and Graph fixes |

Why so much of this is rendered rather than driven through view models: **a broken binding in WPF is
silent.** Nothing throws — the control simply shows nothing, or shows while it should be hidden. Only putting
the window on screen (at `-10000,-10000`) and looking at the result catches it. The host-script suite exists
for the mirror-image reason: `HostScript` is a raw string literal compiled into the app, so no compiler ever
looks at it and a typo surfaces only at runtime, against a live tenant.

### Running them

```powershell
# From the REPO ROOT, after a Debug build (dotnet build -c Debug, or just dotnet build)
pwsh -NoProfile      -File ./app/build/test-hostscript.ps1
pwsh -NoProfile      -File ./app/build/test-favorites.ps1
pwsh -NoProfile      -File ./app/build/test-paste-parser.ps1
pwsh -NoProfile -STA -File ./app/build/test-tabselection.ps1
pwsh -NoProfile -STA -File ./app/build/test-search-dialog.ps1
pwsh -NoProfile      -File ./app/build/test-user-attributes.ps1
pwsh -NoProfile      -File ./app/build/test-silent-failures.ps1
pwsh -NoProfile      -File ./app/build/test-drain.ps1
pwsh -NoProfile -STA -File ./app/build/test-tabselection.ps1
pwsh -NoProfile -STA -File ./app/build/test-search-dialog.ps1
pwsh -NoProfile -STA -File ./app/build/test-paste-dialog.ps1
pwsh -NoProfile -STA -File ./app/build/test-editpane-race.ps1
```

CI runs exactly this set, so a green local run and a green CI run mean the same thing.

### Test doubles

`app/test/UnifiedDirectoryManager.TestSupport` holds the stand-ins, in a **separate project** so nothing
test-only ships in the executable. It builds into the same `debug\` folder, because that is where the suites
load assemblies from — so `dotnet build` on *that* project builds the app too and is the one command CI runs.

| Type | Purpose |
|---|---|
| `FakeDirectoryService` | The interesting one. `HoldLoads` parks a read until `ReleaseLoad`/`FailLoad` is called, which is what makes timing bugs testable — a real directory answers when it likes. It also records every `ApplyChangesAsync`, so a test can assert **which object was written to** |
| `InertGraphService`, `InertExchangeService` | Every call throws; the sign-in flags read false. They exist only so a view model can be *constructed* without a tenant: the view models build child tabs in their constructors and those tabs read the sign-in flags immediately, so passing null crashes before a test starts |

Every unstubbed member throws `NotSupportedException` on purpose. A test that wanders into one should fail
loudly rather than quietly receive a default and assert something meaningless.

Three things decide whether a suite can run at all:

- **`-STA` on the four that render WPF or drive view models** (`test-tabselection`, `test-search-dialog`,
  `test-paste-dialog`, `test-editpane-race`).
  WPF requires a single-threaded apartment; run one of them with `-MTA` and it dies on the first window with
  *"The calling thread must be STA, because many UI components require this."* PowerShell 7 on Windows
  already defaults to STA, so passing `-STA` is belt-and-braces — but pass it, because the default is a host
  setting and not a property of the script.
- **A Debug build first** for `test-favorites`, `test-paste-parser`, `test-search-dialog` and
  `test-paste-dialog` — all four load `debug\UnifiedDirectoryManager.dll` and stop with *"Build first"* or an
  assembly-load error if it isn't there. `test-hostscript` reads `ExchangeService.cs` from source and
  `test-tabselection` builds its own harness, so neither needs a build.
- **The working directory, for the two dialog suites.** `test-search-dialog` and `test-paste-dialog` resolve
  the assembly relative to the **current directory**, so run them from the repo root; the other four derive
  their paths from the script's own location and run from anywhere.

The suites clean up after themselves — the ones that need a store write into a fresh GUID-named folder under
`%TEMP%` and delete it at the end, so none of them touch your `%APPDATA%` data.

## Publish self-contained executables

```powershell
cd app
./build/publish.ps1                           # both win-x64 and win-arm64 -> app/dist/
./build/publish.ps1 -Runtimes win-arm64       # a single RID
```

Output: `app/dist/win-x64/UnifiedDirectoryManager.exe` and `app/dist/win-arm64/UnifiedDirectoryManager.exe`
— self-contained, single-file, compressed, with symbols stripped (`-p:DebugType=none`). No .NET install
needed on the target (Windows 10/11).

## Versioning

The version is the csproj **`<Version>`** (currently `2.3.0`). It drives the assembly version, the in-app
**About** box, and the MSI's version. Bump it before publishing a release. (The native exe's Win32 version
resource may read blank for single-file publishes — that's a known quirk; the About box reads the assembly
version, which is correct.)

## Cutting a release

1. Bump `<Version>` in the csproj; commit.
2. Run the test suites (above) against a Debug build; all six should end `fail=0`.
3. `./build/publish.ps1` to produce both executables.
4. Merge to `master` and tag `vX.Y.Z` (tags use a `v` prefix — `v2.2.0`, `v2.3.0`).
5. Create the GitHub release from the tag and attach the executables, renamed per architecture, e.g.:
   ```powershell
   gh release create vX.Y.Z --title "vX.Y.Z - ..." --notes-file notes.md `
     UnifiedDirectoryManager-X.Y.Z-win-x64.exe UnifiedDirectoryManager-X.Y.Z-win-arm64.exe
   ```
   Both files publish as `UnifiedDirectoryManager.exe`, so the rename is what tells the two apart on the
   release page — and it's the name [Getting Started](Getting-Started) tells people to download.

## Installer (MSI) — optional

Because the exe is self-contained, an installer isn't required — the released `.exe` runs as-is. An MSI is
still available if you want Start-Menu/Add-Remove-Programs integration for GPO/Intune/SCCM deployment; it's
built with the **WiX Toolset v5** (`app/build/build-installer.ps1`, WiX sources in `app/build/installer/`).
The MSI's only payload is `UnifiedDirectoryManager.exe` — no prerequisites to chain in.

```powershell
dotnet tool install --global wix --version 5.0.2          # one-time; v6+ need a paid maintenance-fee EULA
wix extension add -g WixToolset.UI.wixext/5.0.2           # one-time

cd app
./build/build-installer.ps1                # publishes, then builds both MSIs
./build/build-installer.ps1 -SkipPublish   # reuse whatever is already in dist\<rid>
```

Output: `app/dist/UnifiedDirectoryManager-<arch>-<version>.msi`. The version comes from the csproj unless you
pass `-Version`. The script stops any running `UnifiedDirectoryManager` process before it publishes, for the
file-locking reason above.
