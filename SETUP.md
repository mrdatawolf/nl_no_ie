---
port: 2040
start: WoodManagerApp.exe
---

# Setup

## Prerequisites

- **Windows 10/11** (x64)
- **NewLook 8.0 SmartClient** installed at `C:\newlook 8.0 windows\smartclient.exe`
- Network access to the internal update server at `http://192.168.2.245:2040`
- `wdmgr\wdmgrwn.ini` configuration file accessible to SmartClient

For building the C# version only:

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

For building the PowerShell exe version only:

- [ps2exe](https://github.com/MScholtes/PS2EXE) PowerShell module (`Install-Module ps2exe`)

---

## Installation

### Option A — Download the pre-built exe

Download `WoodManagerApp.exe` from the [latest release](https://github.com/mrdatawolf/nl_no_ie/releases/latest/download/WoodManagerApp.exe) and place it anywhere on the machine.

### Option B — Clone and run the PowerShell script

```powershell
git clone https://github.com/mrdatawolf/nl_no_ie.git
cd nl_no_ie
```

Allow scripts to run for the current user (if not already done):

```powershell
Set-ExecutionPolicy -Scope CurrentUser Unrestricted
```

### Option C — Build the C# exe from source

```powershell
git clone https://github.com/mrdatawolf/nl_no_ie.git
cd nl_no_ie\WoodManagerApp
.\cleanup.ps1
```

`cleanup.ps1` cleans previous artifacts, restores packages, builds, and publishes a self-contained single-file executable to:

```
WoodManagerApp\bin\Release\net8.0\win-x64\publish\WoodManagerApp.exe
```

---

## Configuration

Paths and URLs are currently hardcoded in both `WoodManager.ps1` and `WoodManagerApp\Program.cs`:

| Setting | Default value | Description |
|---|---|---|
| `updateFileUrl` | `http://192.168.2.245:2040/NewLook/Wdmgr/Updates/nlupdate.txt` | Internal update server URL |
| `smartClientPath` | `C:\newlook 8.0 windows\smartclient.exe` | Path to NewLook SmartClient |
| `options` | `-iwdmgr\wdmgrwn.ini -cWoodManager` | SmartClient launch arguments |

If your environment uses different values, edit the relevant file before building.

---

## Running

### C# exe

```
WoodManagerApp.exe
```

The console window will close automatically after SmartClient launches.

### PowerShell script

```powershell
.\WoodManager.ps1
```

### Convert PS1 to exe (optional)

Use `convert.ps1` to package the PowerShell script as a standalone exe via ps2exe:

```powershell
.\convert.ps1
```

Output: `WoodManager.exe` in the repo root.

---

## Notes

- The exe is self-contained (.NET 8 runtime bundled) — no .NET installation required on target machines.
- If the update server is unreachable, WoodManager logs a warning and still launches SmartClient.
- The tool exists because Windows 11 removed Internet Explorer, which the legacy NewLook web launcher depended on.
