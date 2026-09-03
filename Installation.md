# Installation

Package Inspector ships as a self-contained, single-file `pkginspector.exe`. There is
no installer, no runtime prerequisite and no elevation requirement.

## Requirements

| Requirement | Value | Where this comes from |
|---|---|---|
| OS | Windows 10 / Windows 11 | `app.manifest` declares only the Windows 10/11 `supportedOS` GUID |
| Minimum platform floor | 6.1 | `SupportedOSPlatformVersion` in `pkginspector.csproj` — this is the compiler's API floor, not a tested target |
| Architecture | x64 or ARM64 | The release workflow publishes `win-x64` and `win-arm64` only |
| .NET runtime | None required | Published `--self-contained true` with `PublishSingleFile` |
| Privileges | Standard user | `app.manifest` requests `asInvoker`, `uiAccess="false"` |
| DPI | Per-monitor v2 | `ApplicationHighDpiMode` in the project file |

There is no x86 (32-bit) release. `build.ps1 -Architecture auto` will fall back to a
`win-x86` runtime identifier on a machine that reports neither AMD64 nor ARM64, but
no such build is published.

`msi.dll` is a Windows component and is always present, so MSI inspection needs
nothing extra installed. The WiX toolset itself is **not** a prerequisite — only the
`WixToolset.Dtf.WindowsInstaller` managed wrapper, which is compiled into the binary.

## Install from a release ZIP

This is the only published distribution channel. There is no MSI, no `.nupkg`, no
winget manifest and no Chocolatey package for Package Inspector itself.

Download the architecture-appropriate ZIP from the
[releases page](https://github.com/windowsadmins/pkg-inspector/releases):

| Artifact | For |
|---|---|
| `pkginspector-x64.zip` | Intel / AMD 64-bit |
| `pkginspector-arm64.zip` | ARM64 devices |

Each ZIP contains exactly one file, `pkginspector.exe`. Extract it to a directory of
your choice:

```powershell
Expand-Archive -Path .\pkginspector-x64.zip -DestinationPath 'C:\Program Files\PkgInspector' -Force
```

Add that directory to the machine `PATH` so the command resolves in any shell:

```powershell
$dir = 'C:\Program Files\PkgInspector'
$path = [Environment]::GetEnvironmentVariable('PATH', 'Machine')
if ($path -notlike "*$dir*") {
    [Environment]::SetEnvironmentVariable('PATH', ($path.TrimEnd(';') + ";$dir"), 'Machine')
}
```

Writing the machine `PATH` requires an elevated shell. Open a new shell afterwards —
`PATH` changes do not reach already-running processes.

`C:\Program Files\PkgInspector` is the location the project's own packaging metadata
has always used (`install_location` in `build-info.yaml`, and the `postinstall.ps1`
that `build.ps1` generates), so it is the path the rest of this wiki assumes. Nothing
in the code requires it.

## Release binaries are unsigned

The GitHub Actions release workflow publishes the binaries **without a code
signature**, and says so in the release body it generates. On a fleet with WDAC,
AppLocker or SmartScreen enforcement this matters: sign them with your own
certificate before distributing.

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 `
    /n "Your Certificate Name" 'C:\Program Files\PkgInspector\pkginspector.exe'
```

Building locally with `build.ps1` signs automatically if a usable code-signing
certificate is present — see [Development](Development#code-signing).

## Verify the install

Confirm the binary resolves and reports its version. The version string is derived
from the assembly version and rendered as `YYYY.MM.DD.HHMM` on the welcome screen.

```powershell
(Get-Command pkginspector).Source
```

Confirm CLI mode works, which also proves the console-attach path is functioning:

```powershell
pkginspector --help
```

Confirm MSI reading works against any MSI already on the machine:

```powershell
pkginspector "$env:SystemRoot\Installer\*.msi"
```

That last command opens the GUI. If the window appears with a populated
**MSI Identity** panel, `msi.dll` interop is working.

## File associations

The installer does not register any file association or shell verb. To make
double-clicking a `.msi` open Package Inspector instead of running it, you would have
to change the association yourself — which is a decision with real consequences on a
managed machine, since it changes what happens when *anyone* double-clicks an
installer. The safer pattern is a right-click "Send to" shortcut:

```powershell
$ws = New-Object -ComObject WScript.Shell
$lnk = $ws.CreateShortcut("$env:APPDATA\Microsoft\Windows\SendTo\Package Inspector.lnk")
$lnk.TargetPath = 'C:\Program Files\PkgInspector\pkginspector.exe'
$lnk.Save()
```

## Upgrade

Replace `pkginspector.exe` with the newer one. There is no upgrade logic, no
migration and no version check. The only persistent state is the recent-packages
list, which is a plain text file and is not touched by an upgrade — see
[Configuration](Configuration#recent-packages-list).

## Uninstall

Delete the directory and remove it from `PATH`. Optionally remove the per-user state
directory.

```powershell
Remove-Item 'C:\Program Files\PkgInspector' -Recurse -Force
```

```powershell
$dir = 'C:\Program Files\PkgInspector'
$path = [Environment]::GetEnvironmentVariable('PATH', 'Machine')
[Environment]::SetEnvironmentVariable('PATH', (($path -split ';' | Where-Object { $_ -and $_ -ne $dir }) -join ';'), 'Machine')
```

```powershell
Remove-Item "$env:APPDATA\PkgInspector" -Recurse -Force -ErrorAction SilentlyContinue
```

Nothing is written to the registry, no service is registered, and no scheduled task
is created. Temporary extraction directories under `%TEMP%\pkginspector_<guid>` are
deleted by the inspector when it finishes reading a ZIP-based package; the ones
created for "Export" and "Open With" are deliberately left behind for the external
editor to read, so `%TEMP%` may accumulate a few of them
([details](Troubleshooting#temp-directories-accumulate)).

## Build from source

See [Development](Development) for prerequisites and the full build script surface.
The short version:

```powershell
git clone https://github.com/windowsadmins/pkg-inspector.git
cd pkg-inspector
.\build.ps1 -Architecture x64
```

Output lands in `.\build\x64\pkginspector.exe`. Note that `build.ps1` publishes in
**folder mode** (`PublishSingleFile=false`), so that directory contains the runtime
alongside the executable — unlike the release ZIP, which is a true single file.
