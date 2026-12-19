# Build notes: Windows Terminal v1.25.3131.0 on Visual Studio 2026

Verified on a Windows 11 host with:

- Visual Studio Professional 2026 (18.2.11415.280), MSVC 14.50.35717, platform toolset **v145**
- Windows SDK 10.0.26100.0
- vcpkg tool `2026-11-30` (the one bundled with VS2026 is older and does not detect VS2026)
- A full `microsoft/vcpkg` registry clone checked out before 2026-11-30

Target: `Debug|x64`, `Terminal\CascadiaPackage` (produces the MSIX and
`bin\x64\Debug\WindowsTerminal\WindowsTerminal.exe`). Nothing is deployed or registered.

## 1. vcpkg: VS2026 is not detected by the bundled vcpkg

The vcpkg bundled with VS2026 is `2025-09-03`; it only finds the VS2019 Build Tools
instance and refuses the manifest triplet:

```
error: in triplet x64-windows-static: Unable to find a valid Visual Studio instance
  with toolset version v145
```

Workaround: use a newer vcpkg tool and a full vcpkg registry clone.

```powershell
# vcpkg.exe from https://github.com/microsoft/vcpkg-tool/releases (2026-11-30 or newer)
git clone https://github.com/microsoft/vcpkg.git D:\vcpkg-root
cd D:\vcpkg-root
git checkout <a commit from around the tool release date>

# in the terminal repo:
D:\vcpkg-root\vcpkg.exe install --triplet x64-windows-static `
  --x-manifest-root=. --x-install-root=obj/x64/vcpkg --x-feature=terminal `
  --overlay-triplets=dep/vcpkg-overlay-triplets --vcpkg-root=D:\vcpkg-root
```

Then make MSBuild use it: `<VcpkgRoot>` must be passed as a **global property**
(`/p:VcpkgRoot=D:\vcpkg-root`), because Visual Studio's own props already set
`VcpkgRoot` before `common.build.pre.props` runs. `vcpkg.exe` must exist in that root.

## 2. LNK1112: lib.exe defaults to X86 under MSVC 14.50

`Microsoft.Terminal.Settings.Model.Lib` fails with:

```
LINK : warning LNK4068: /MACHINE not specified; defaulting to X86
...\VisualStudioGenerator.obj : fatal error LNK1112: module machine type 'x64' conflicts with target machine type 'x86'
```

The repo sets `Lib.TargetMachine` only for Win32. The generated `.res` input causes
`lib.exe` to run a link pass without machine info. `/p:LibAdditionalOptions=/MACHINE:X64`
does not work (it is recomputed from item metadata). Use
`build-kit/worker-overrides.targets`, which sets `TargetMachine=MachineX64` on `Lib`
items right before the `Lib` target:

```
/p:ForceImportAfterCppTargets=<repo>\build-kit\worker-overrides.targets
```

## 3. WMC9999: XAML compiler crash on a ResourceDictionary page

`Microsoft.Terminal.Settings.Editor` fails with:

```
Xaml Internal Error error WMC9999: Value cannot be null. Parameter name: name
  at Microsoft.Windows.UI.Xaml.Common.targets(354,5)
```

The SDK 26100 XAML compiler crashes in `CompileXamlInternal.CheckIsHybridCppWinRTCx`
when a page without `x:Class` (`CommonResources.xaml`, a ResourceDictionary) is
compiled in a project that has `XamlCppWinRTLocalAssembly` items. These projects are
pure C++/WinRT, so the same `build-kit/worker-overrides.targets` clears that item
list before `MarkupCompilePass1`.

(Using `/p:UseXamlCompilerExecutable=true` also gets past pass 1, but pass 2 still
crashes; clearing the item list is the fix that completes the build.)

## Full command

```powershell
$vs = 'C:\Program Files\Microsoft Visual Studio\18\Professional'
cmd /c "`"$vs\VC\Auxiliary\Build\vcvars64.bat`" >nul && set" | ForEach-Object {
  if ($_ -match '^([^=]+)=(.*)$') { Set-Item "Env:$($matches[1])" $matches[2] }
}
$env:VCPKG_ROOT = 'D:\vcpkg-root'
& "$vs\MSBuild\Current\Bin\MSBuild.exe" .\OpenConsole.slnx `
  /p:Configuration=Debug /p:Platform=x64 /p:AppxSymbolPackageEnabled=false `
  /p:ForceImportAfterCppTargets=D:\path\to\worker-overrides.targets `
  /t:Terminal\CascadiaPackage /m /nologo /v:m
```

Expected result: `0 errors`, MSIX at
`src\cascadia\CascadiaPackage\AppPackages\CascadiaPackage_0.0.1.0_x64_Debug_Test\`,
and the app binaries in `bin\x64\Debug\WindowsTerminal\`.

## Testing the build locally (side-by-side, does not touch the stock Terminal)

The MSIX is unsigned; the easiest path on a dev machine is the loose layout:

```powershell
# from an elevated or Developer Mode PowerShell
Add-AppxPackage -Register bin\x64\Debug\WindowsTerminal\AppxManifest.xml
```

The dev package identity is `WindowsTerminalDev`, separate from the stock
`Microsoft.WindowsTerminal`, so both can coexist. Remove with:

```powershell
Get-AppxPackage WindowsTerminalDev | Remove-AppxPackage
```
