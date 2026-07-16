# Building & Releasing

## Prerequisites

- **.NET 10 SDK** and the **.NET 10 Windows Desktop runtime**.
- Windows (WPF target `net10.0-windows`).

## Repo layout

```
app/
  src/UnifiedDirectoryManager/     the WPF app (Models / Services / ViewModels / Views / Native)
  build/publish.ps1                self-contained single-file publish for both architectures
  README.md                        the in-app user guide (embedded via Help ▸ View README)
docs/                              v2.0 Exchange Online plan + engineering spike findings
README.md                         repo landing page
```

## Build & run

```powershell
cd app
dotnet build src/UnifiedDirectoryManager/UnifiedDirectoryManager.csproj -c Release   # compile
dotnet run  --project src/UnifiedDirectoryManager                                    # run from source
```

Debug builds land in a top-level `./debug/` folder (a short, easy-to-launch path).

### WPF build gotchas

- If a build throws a `wpftmp` `CS2001`/`CS1504` (`.g.cs` not found / file locked), run
  `dotnet build-server shutdown` then rebuild (add `-nodeReuse:false`). Build-server nodes / the C# Dev Kit
  can hold `obj/` files. Cleaning `obj/` + `bin/` also helps.
- **The app locks its output while running.** A `dotnet build` with the app open compiles fine but **can't
  overwrite** `debug\UnifiedDirectoryManager.dll` / `.exe` — you'd keep running the old code. **Close the
  app before building for deploy**, then verify the deployed binary is fresh.

## Publish self-contained executables

```powershell
cd app
./build/publish.ps1                           # both win-x64 and win-arm64 -> app/dist/
./build/publish.ps1 -Runtimes win-arm64       # a single RID
```

Output: `app/dist/win-x64/UnifiedDirectoryManager.exe` and `app/dist/win-arm64/UnifiedDirectoryManager.exe`
— self-contained, single-file, compressed. No .NET install needed on the target (Windows 10/11).

## Versioning

The version is the csproj **`<Version>`** (e.g. `2.0.0`). It drives the assembly version and the in-app
**About** box. Bump it before publishing a release. (The native exe's Win32 version resource may read blank
for single-file publishes — that's a known quirk; the About box reads the assembly version, which is correct.)

## Cutting a release

1. Bump `<Version>` in the csproj; commit.
2. `./build/publish.ps1` to produce both executables.
3. Merge to `master` and tag `vX.Y.Z` (tags use a `v` prefix).
4. Create the GitHub release from the tag and attach the executables, renamed per architecture, e.g.:
   ```powershell
   gh release create vX.Y.Z --title "vX.Y.Z - ..." --notes-file notes.md `
     UnifiedDirectoryManager-X.Y.Z-win-x64.exe UnifiedDirectoryManager-X.Y.Z-win-arm64.exe
   ```

## Installer (MSI) — optional

Because the exe is self-contained, an installer isn't required — the released `.exe` runs as-is. An MSI is
still available if you want Start-Menu/Add-Remove-Programs integration for GPO/Intune/SCCM deployment; it's
built with the **WiX Toolset v5** (`app/build/build-installer.ps1`, WiX sources in `app/build/installer/`).
The MSI's only payload is `UnifiedDirectoryManager.exe` — no prerequisites to chain in.
