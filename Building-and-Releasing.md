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
  build/test-*.ps1                 the test suites (below)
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
the path the test suites load the assembly from). Release, publish and installer builds are
unaffected by that redirect.

### WPF build gotchas

- If a build throws a `wpftmp` `CS2001`/`CS1504` (`.g.cs` not found / file locked), run
  `dotnet build-server shutdown` then rebuild (add `-nodeReuse:false`). Build-server nodes / the C# Dev Kit
  can hold `obj/` files. Cleaning `obj/` + `bin/` also helps.
- **Build the way CI does**: `dotnet build app/test/UnifiedDirectoryManager.TestSupport/UnifiedDirectoryManager.TestSupport.csproj
  -c Debug -warnaserror`. With `-warnaserror`, unreachable code (`CS0162`) and a field never assigned
  (`CS0649`) are errors, which matters when you disable a branch by hand.
- **Errors that are noise, not your change**: `BG1002`, `MC1000`, `CS2001`, and right after wiping `obj/`,
  `CS0103`/`CS0117`/`CS0120`/`CS0305`/`CS5001`. They come from the editor's design-time builds racing the real
  one over `obj/`. The reliable reset is `dotnet build-server shutdown`, delete `obj/` and `bin/` of both
  projects, wait 15-20 seconds, `dotnet restore`, build again. Treat an error as real only when it names a
  file you changed.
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

Windows is not a preference here: the app targets `net10.0-windows`, and eleven suites run in a single-threaded
apartment, most of them rendering real WPF windows off-screen.

## Test suites

Twenty-eight PowerShell suites live in `app/build/`, 2,400 checks at the time of writing (December 2026).
They are plain `pwsh` scripts, not a test framework: each prints `PASS` / `FAIL` per check, ends with
`pass=<n> fail=<n>`, and **exits 1** if anything failed. Many are named after the code-review finding they
pin (F1-F28; see `docs/code-review-2.3.1-findings.md`).

**Without a window** (`pwsh -NoProfile -File`):

| Suite | Checks | What it covers |
|---|---|---|
| `test-hostscript` | 263 | The Exchange Online host script embedded in `ExchangeService.cs`: parsed, and its projections and write paths unit-tested against stubs |
| `test-user-attributes` | 150 | `UserAttributeBuilder`, the resolver behind New User, Copy User and Bulk Create: what is written, what is not, one token resolver for all three |
| `test-directory-writes` | 129 | F5 and F10: membership writes are directed modifies with a per-member retry, and the Contact/User filters |
| `test-favorites` | 113 | Pinned favourites: scoping, de-duplication, ordering, the settings round trip |
| `test-creation-log` | 94 | The creation record New User and Copy User copy or save, and that it never contains a password or access pass |
| `test-paste-parser` | 92 | `PastedMemberParser`: cleaning, shape detection, the resolution ladder |
| `test-deleted-objects` | 91 | The Deleted Objects view (AD Recycle Bin) |
| `test-newuser-sync` | 83 | F24: the post-create sync follows the ticked cloud groups |
| `test-graph-identity` | 82 | F7: reconfiguring the tenant drops the previous tenant's sign-in |
| `test-group-export` | 56 | Exporting group members to CSV, and appending to an export |
| `test-csv-import` | 38 | F12: Bulk Create's CSV importer refuses read-only, multi-valued and DN columns |
| `test-exchange-channel` | 32 | F1, F6, F14, F15: the Exchange channel's timeout, disconnect and session ownership, over a real `pwsh` pipe |
| `test-silent-failures` | 28 | F2, F3, F4, F9: cancelled is not success, and Graph reads page instead of swallowing |
| `test-entra-sync` | 27 | F22: the Entra Connect delta sync times out and can be cancelled, killing its helper |
| `test-settings-store` | 23 | F8: a torn settings write no longer destroys the favourites |
| `test-drain` | 19 | `PageDrain`, the paging loop behind every "read the whole list" call |

**In a single-threaded apartment** (`pwsh -NoProfile -STA -File`), because they render WPF or drive view models
whose continuations need a dispatcher:

| Suite | Checks | What it covers |
|---|---|---|
| `test-ui-placement` | 315 | `docs/ui-placement-audit.md`: every action is where the audit put it, menus never repeat an accelerator |
| `test-group-rename` | 184 | Renaming every kind of group, through the service that owns it; GUID-backed group references in templates and scenarios |
| `test-user-rename` | 143 | Renaming users (names, logon names and the address independently); the GUID-backed default manager; finding a renamed user's cloud copy by SID |
| `test-editpane-race` | 89 | F2: overlapping loads must not let a Save write one object's values onto another |
| `test-busy-indicator` | 73 | The edit pane's busy bar and step messages, and the pane disabled while it reads or writes |
| `test-change-log` | 118 | "Save a log of these changes": the checkbox on each save dialog and on Bulk Edit, and what the file says about changes made, refused and never tried |
| `test-user-forms` | 66 | The detail fields every user form shares (New User, Copy User, a Bulk Create row, the template editor) and what each writes; the 20-character logon-name limit in all three creating forms |
| `test-cloudpane-race` | 33 | F18, F19: the cloud pane's two staleness races |
| `test-oupicker-alert` | 29 | F27, F28: the OU picker keeps its seeded selection; `Alert` with no window |
| `test-tabselection` | 12 | The pane's tab strip (`CompositeCollection`) selection bug |
| `test-search-dialog` | 11 | Advanced Search's saved-search Pin button renders and behaves |
| `test-paste-dialog` | 7 | The paste dialog's review grid binds, and an unsettled grid cannot be committed |

Why so much of this is rendered rather than driven through view models: **a broken binding in WPF is
silent.** Nothing throws; the control simply shows nothing, or shows while it should be hidden. Only putting
the window on screen (off to the side) and looking at the result catches it. The host-script suite exists for
the mirror-image reason: `HostScript` is a raw string literal compiled into the app, so no compiler ever
looks at it and a typo surfaces only at runtime, against a live tenant.

### Running them

```powershell
# From the REPO ROOT, after building the way CI does:
dotnet build app/test/UnifiedDirectoryManager.TestSupport/UnifiedDirectoryManager.TestSupport.csproj -c Debug -warnaserror

$plain = 'test-favorites', 'test-paste-parser', 'test-hostscript', 'test-user-attributes', 'test-silent-failures',
         'test-drain', 'test-settings-store', 'test-exchange-channel', 'test-directory-writes', 'test-csv-import',
         'test-graph-identity', 'test-entra-sync', 'test-newuser-sync', 'test-creation-log', 'test-group-export',
         'test-deleted-objects'
$sta   = 'test-tabselection', 'test-paste-dialog', 'test-search-dialog', 'test-editpane-race', 'test-cloudpane-race',
         'test-oupicker-alert', 'test-ui-placement', 'test-busy-indicator', 'test-group-rename', 'test-user-rename',
         'test-user-forms', 'test-change-log'
foreach ($s in $plain) { pwsh -NoProfile      -File "./app/build/$s.ps1" }
foreach ($s in $sta)   { pwsh -NoProfile -STA -File "./app/build/$s.ps1" }
```

CI runs exactly these two lists, taken from [`.github/workflows/build-and-test.yml`](../blob/master/.github/workflows/build-and-test.yml).
**A new suite is not run anywhere until it is added to that file.**

### Test doubles

`app/test/UnifiedDirectoryManager.TestSupport` holds the stand-ins, in a **separate project** so nothing
test-only ships in the executable. It builds into the same `debug\` folder, because that is where the suites
load assemblies from, so `dotnet build` on *that* project builds the app too and is the one command CI runs.

| Type | Purpose |
|---|---|
| `FakeDirectoryService` | The directory, in memory. Records every `ApplyChangesAsync`, move and rename so a test asserts **what was written, to which object, in which order**. `HoldLoads` / `HoldWrites` park a read or write until the test releases it, which is what makes timing bugs testable; `HoldGuidLookups` does the same for GUID lookups. `FailWritesFor` / `FailRenamesFor` refuse chosen objects. `ObjectGuids`, `Sids`, `AddressOwners`, `UpnOwners`, `ExistingDns`, `ExistingSams` answer the uniqueness checks. `StoreWrites` (off by default) applies successful Set/Clear writes to the stored object, so a read-back sees them |
| `InertGraphService`, `InertExchangeService`, `InertDialogService` | Let a view model be *constructed* without a tenant or a screen. Every member is virtual and throws by name unless overridden, so a test overrides the calls it exercises and anything it forgets fails loudly. Two deliberate exceptions: the Graph SID lookup answers "no match" (every user the edit pane opens is looked up by SID first), and the dialog service records confirmations and rename requests and answers them from settable properties |
| `HoldableGraphService`, `HoldableExchangeService` | Park one read (a user's cloud groups, a mailbox) until released |
| `RenameGraphService`, `RenameExchangeService` | The cloud half of a rename, in memory: groups and users by ID/UPN/SID, naming policies, address owners, recipient conflicts, verified domains, and the lookups the edit pane makes |

Three things decide whether a suite can run at all:

- **`-STA` on the second list.** WPF requires a single-threaded apartment; run one of them with `-MTA` and
  it dies on the first window with *"The calling thread must be STA"*. PowerShell 7 on Windows already
  defaults to STA, but pass it: the default is a host setting, not a property of the script.
- **A Debug build first.** Almost every suite loads `debug\UnifiedDirectoryManager.dll` and the TestSupport
  assembly and stops with *"Build first"* if they are missing. `test-hostscript` reads `ExchangeService.cs`
  from source and `test-tabselection` builds its own harness.
- **Run from the repo root.** A few suites resolve paths from the current directory.

The suites clean up after themselves: the ones that need a store write into a fresh GUID-named folder under
`%TEMP%` and delete it at the end. **A suite must never touch real user state** (`%APPDATA%` stores, the
Entra sign-in record, the clipboard): an earlier suite deleted the developer's own Entra sign-in on every run
for weeks before anyone noticed. Give every destructive path a seam a test can point elsewhere.

### Writing a suite: what has cost time before

- **Assert behaviour, not source text.** A check that greps the source for a pattern passed for weeks while
  the feature it guarded was entirely broken. Drive the real object, or render the real window, and assert
  what it does.
- **Continuations need a dispatcher.** Set a `DispatcherSynchronizationContext` at the top, as the app has, and
  wait for tasks with a helper that pumps the dispatcher and **never** blocks on an unfinished task: its
  remainder needs the thread you would be blocking.
- **PowerShell traps.** `-eq` and `-like` ignore case (use `-ceq` where case is the point: `SMTP:` versus
  `smtp:`); variables are case-insensitive, and a parameter can shadow a script variable through dynamic
  scoping (never name a helper's parameter `$s` in a suite that uses `$s`); typographic quotes in app messages
  break `-like` patterns; `New-Object` returns a wrapped object that reflection's `Invoke` rejects (use
  `[Type]::new()`); init-only properties are set by reflection or through a small `Add-Type` probe.

### Mutation checks

The busy indicator, group rename, user rename and the shared user forms were each checked by **mutation**: a
throwaway script plants one deliberate bug at a time, rebuilds with `-warnaserror`, runs the suite that
should catch it, and counts the mutation as caught only if the **failing check is the one named for it**.
A failure elsewhere means the right check is missing. Group rename finished at 58 of 58, user rename with the
forms and the logon-name limit at 101 of 101, and the change log at 70 of 70.

The scripts lived in session scratch folders and are not kept; this is the recipe:

- Each mutation replaces an anchor that must occur **exactly once** in its file; check every anchor before
  running anything.
- Keep the original files **on disk** as well as in memory, so a run killed from outside can be restored.
- A mutant that does not build is inconclusive, not caught. Disable a condition with
  `&& string.Empty.Length > 0` rather than `if (false)` (`CS0162` under `-warnaserror`), and replace a
  statement with `{ }` rather than a comment when a method must still return.
- Build errors outside the mutated file are the WPF noise above: reset and retry. An error in the mutated
  file is real.
- Give each suite run a timeout: a hung suite is inconclusive, not caught.
- **Run the mutants in copies of the source, not in the working tree**, and several copies at once. The output
  path is relative to the project, so each copy builds into its own `debug\`. Three copies took the change
  log's mutants from most of an hour to a few minutes, no editor races them for `obj/`, and a run killed
  halfway leaves nothing to restore. Don't call `dotnet build-server shutdown` there: it stops the other
  copies' compiler too.
- After the run, confirm every file is restored, rebuild, and run the suites once more.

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

The version is the csproj **`<Version>`** (`2.3.11` at the time of writing). It drives the assembly version, the in-app
**About** box, and the MSI's version. Bump it before publishing a release. (The native exe's Win32 version
resource may read blank for single-file publishes — that's a known quirk; the About box reads the assembly
version, which is correct.)

## Cutting a release

1. Bump `<Version>` in the csproj; commit.
2. Run the test suites (above) against a Debug build; every one should end `fail=0`. CI runs the same lists on
   every push, so a green run on the release commit is the same check.
3. `./build/publish.ps1` to produce both executables.
4. Merge to `master` and tag `vX.Y.Z` (tags use a `v` prefix — `v2.2.0`, `v2.3.0`).
5. Create the GitHub release from the tag and attach the executables, renamed per architecture, and the two
   MSIs (see *Installer* below), e.g.:
   ```powershell
   gh release create vX.Y.Z --title "vX.Y.Z — ..." --notes-file notes.md `
     UnifiedDirectoryManager-X.Y.Z-win-x64.exe UnifiedDirectoryManager-X.Y.Z-win-arm64.exe `
     UnifiedDirectoryManager-x64-X.Y.Z.msi UnifiedDirectoryManager-arm64-X.Y.Z.msi
   ```
   Both files publish as `UnifiedDirectoryManager.exe`, so the rename is what tells the two apart on the
   release page — and it's the name [Getting Started](Getting-Started) tells people to download.
6. Update the landing page and the wiki. The root README's *On master, not yet released* block becomes the
   release block, and the wiki Home's matching section becomes *What's in X.Y.Z*. Pages already tag each feature
   with the version it was written for, *(X.Y.Z.)*; if the number changed, change those too.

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
