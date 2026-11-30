# VMDK to VHD Converter for App Volumes

A small Windows GUI that converts App Volumes package files from **VMDK to VHD** using the official `vmdk2vhdconverter.exe` from **App Volumes Utilities**.

It checks all prerequisites first, shows what is missing with one-click fixes, runs the converter for you, and places the `.vhd` and `.json` files directly in your target folder (for example your App Volumes `Packages` share over UNC).

## Screenshots

<img width="999" height="731" alt="image" src="https://github.com/user-attachments/assets/83c0db0a-5a10-4567-9c05-af50558145ba" />

<img width="999" height="729" alt="image" src="https://github.com/user-attachments/assets/16d4cb22-36bd-4ae5-ba5f-6a040988dfc5" />

<img width="741" height="456" alt="image" src="https://github.com/user-attachments/assets/b4aa4a7b-c0e6-46f6-9dc8-e69cac1ab920" />

<img width="997" height="728" alt="image" src="https://github.com/user-attachments/assets/2363fd26-689d-4171-a81f-387836ee1f6d" />

<img width="997" height="729" alt="image" src="https://github.com/user-attachments/assets/02c035e1-1ff6-4ca0-8a58-684dce7f7263" />

---

## Features

- **Prerequisite checks** with clear status: `OK`, `Action needed`, `Warning`.
- **One-click fixes** where possible: restart as administrator, locate the converter, install the VMware PowerShell module, import the VDDK folder.
- **Four source modes**: local single VMDK, local folder, datastore single VMDK, datastore folder.
- **Datastore mode** with vCenter / ESXi credentials. The password is never written to logs.
- **Writable Volume** option with a warning about its limitations.
- **Output in one place**: the `.vhd` and its `.json` land directly in the target folder, not in a sub-folder.
- **Live activity log** and saved run logs.
- **How to** dialog inside the app.
- **Light, Dark or System** theme, saved per user.

---

## Requirements

| Requirement | Details |
|---|---|
| App Volumes | **2603 or later** (build 4.21+). Supported: 2603 (4.21), 2606 (4.22), 2609 (4.23). Not supported: 2512 (4.20). |
| Operating system | Windows with **Windows PowerShell 5.1** |
| Rights | Administrator (the app asks for elevation itself) |
| App Volumes Utilities | Installed. Converter expected at `C:\Program Files\Omnissa\AppVolumes\Utilities\vmdk2vhdconverter.exe` |
| VMware VDDK (Windows) | The `bin` folder content copied to the `libs` folder next to the converter (`vixDiskLib.dll` must be there). Download it from the official Broadcom developer portal: https://developer.broadcom.com/ (Unofficial mirror: https://archive.org/download/vmware-vix-disklib/VMware-vix-disklib-9.0.1.0.24964809.x86_64.zip) |
| Visual C++ 2015-2022 Redistributable (x64) | Required by the converter. The app warns if it is not detected. |
| VMware.VimAutomation.Core PowerShell module | Only for **datastore mode**. Install it with the app, or enter the Datastore ID (moRef / UUID) manually. |

---

## Quick start

### Option 1: EXE (compiled)

1. Run `VMDK to VHD Converter.exe`. Accept the administrator prompt.
2. Unblock the file if needed.
3. Check the **Setup** page. Every row should show `OK`. Double-click a row to fix it when a fix is offered.
4. Go to **Convert**, choose the source type and the source file or folder, and set the target folder.
5. Click **Run Conversion**. The app switches to **Activity** and shows the live output.

### Option 2: BAT and PS1 (script)

Double-click `Start-VMDK to VHD Converter.bat`. It runs:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File "VMDK to VHD Converter.ps1"
```

The script relaunches itself as administrator when needed. Run it as administrator yourself if you prefer.

### Self-test

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File "VMDK to VHD Converter.ps1" -SelfTest
```

Runs the internal checks (process streaming, argument building, version mapping, theme resolution, How to dialog) without opening the window.

---

## Source and target modes

| Mode | Source | Target |
|---|---|---|
| Local: single VMDK file | A `.vmdk` file | A `.vhd` file name |
| Local: folder | A folder with `.vmdk` files | A folder |
| Datastore: single VMDK file | `[datastore1] folder/name.vmdk` | A `.vhd` file name |
| Datastore: folder | `[datastore1] folder` | A folder |

Datastore mode also needs the vCenter / ESXi server, a username, a password, and the Datastore ID (unless the VMware PowerShell module is installed).

### Output

- The converter writes its output into a folder named like the `.vhd`. The app moves the `.vhd` and `.json` up into the target folder and removes the empty sub-folder.
- After a successful run you are asked whether to open the folder with the new file selected.

---

## Files

| File | Purpose |
|---|---|
| `VMDK to VHD Converter.ps1` | The application (Windows PowerShell 5.1, Windows Forms). The icon is embedded. |
| `Start-VMDK to VHD Converter.bat` | Launcher for the script |
| `VMDK to VHD Converter.exe` | Optional compiled version (for example with Win-PS2EXE). The icon is embedded, so no other files are needed. |

Run logs are saved to `Documents\AppVolumesVmdkToVhd\Runs`. Converter logs are in `C:\ProgramData\Omnissa\AppVolumes\Logs`.

---

## Troubleshooting

- **Version check fails**: the app reads `HKLM:\SOFTWARE\Omnissa\AppVolumes\Manager`, value `ProductVersion`. If that is missing, it falls back to the Utilities uninstall entry and then to the converter file version.
- **VDDK libraries missing**: click **Import VDDK folder...** and select the extracted VDDK `bin` folder (the one containing `vixDiskLib.dll`).
- **Datastore ID needed**: install the VMware PowerShell module with **Install PS module**, or type the moRef / UUID in the field.
- **Converter errors**: open **Open App Volumes Logs** on the Activity page.

---

## Notes and disclaimer

- This is an **unofficial community tool**. It is not made or supported by Omnissa or Broadcom.
- The VDDK is licensed by Broadcom. Download it from the official source and follow its license terms.
- Test on a copy first. Writable Volumes cannot be expanded, moved, backed up or restored after conversion.
- Method A (direct conversion with `vmdk2vhdconverter.exe`) is the only conversion path in this tool.

---

## Author

Created by **Maor Zohar** | Senior EUC Consultant
