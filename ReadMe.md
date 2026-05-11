<p align="center">
  <img src="./WoodManager.png" width="100em" height="100em">
</p>

# WoodManager

A launcher for **NewLook 8.0 SmartClient** on systems without Internet Explorer — such as Windows 11. On startup it downloads the latest update file from the internal update server, then launches SmartClient with the WoodManager profile.

Two delivery formats are available:

| Version | File | Use when |
|---|---|---|
| Compiled C# exe | `WoodManagerApp.exe` | Preferred — no PowerShell setup required |
| PowerShell script | `WoodManager.ps1` | Fallback or scripting environments |

---

## Quick Start

### Exe version (recommended)

[Download WoodManagerApp.exe](https://github.com/mrdatawolf/nl_no_ie/releases/latest/download/WoodManagerApp.exe)

Run it. No installation required — it is a self-contained Windows x64 executable.

### PowerShell version

1. Allow user-level script execution (one-time):

```powershell
Set-ExecutionPolicy -Scope CurrentUser Unrestricted
```

2. Run the script:

```powershell
.\WoodManager.ps1
```

---

## What it does

1. Downloads `nlupdate.txt` from the internal update server (`http://192.168.2.245:2040/NewLook/Wdmgr/Updates/`).
2. Launches `C:\newlook 8.0 windows\smartclient.exe` with the WoodManager profile (`-iwdmgr\wdmgrwn.ini -cWoodManager`).
3. Exits after one second.

See [SETUP.md](SETUP.md) for prerequisites, configuration, and build instructions.
