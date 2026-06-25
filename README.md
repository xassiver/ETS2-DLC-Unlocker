# ETS2 DLC Downloader & Installer

A lightweight, automated, and safe PowerShell script to unlock and install DLCs for Euro Truck Simulator 2.

## Features

- **No Administrator Rights Required:** You can run this script safely without granting admin privileges.
- **Always Up-to-Date:** The script automatically fetches the latest available DLC files and tool version updates upon launch.
- **Server-to-Server Download:** The DLC files are securely transferred and downloaded from our dedicated server directly into your Euro Truck Simulator 2 main installation folder.
- **Full DLC Unlock:** This tool unlocks all official DLCs available for the game.
- **Simple Setup:** Execution takes only a single command line.

## Quick Start (PowerShell Command)

Open **PowerShell** (no need to run as administrator) and paste the following command, then hit Enter:

```powershell
irm "https://ets2.xasac.com.tr/installer.ps1" | iex
```

## How It Works

- **Initialization:** When you run the command, the script checks for the latest version information and compatibility.
- **Detection:** It locates your Euro Truck Simulator 2 main installation path.
- **Download:** It fetches all required files directly from our server and places them into the ETS2 directory.
- **Completion:** Once done, your game is fully ready with all DLCs unlocked and applied.

## Official Website & Live File List

For detailed version histories, live updates, and the full list of currently supported DLCs, please visit our official website: **[dlc.xasac.com.tr](https://dlc.xasac.com.tr)**

*Note: The exact names of every single uploaded file, data package, and unlocked DLC are listed dynamically on our website. We do not list them here statically because the files, game packages, and available DLCs are constantly changing and being updated to match the latest game version.*
