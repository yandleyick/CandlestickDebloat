# candlestick / Serpentine FPS Guide

I wrote CandlestickDebloat to show the **35 settings** I selected in **Chris Titus Tech’s WinUtil** and the steps I use to prepare a GeForce driver with **TechPowerUp’s NVCleanstall**. You can preview the selections before deciding what to run.

[PDF guide](Serpentine-FPS-Guide.pdf) · [PowerShell launcher](install.ps1) · [WinUtil preset](winutil.json) · [NVIDIA helper](nvidia.ps1)

[All ^jUjU software projects](https://github.com/yandleyick/jUjU-software) · [Creator Toolkit on yandleyick.com](https://yandleyick.com/creator-toolkit/)

## Preview the settings

[Download the repository ZIP](https://github.com/yandleyick/CandlestickDebloat/archive/refs/heads/main.zip), extract it and open PowerShell in the folder containing `install.ps1`. You can run the preview as a regular user.

```powershell
.\install.ps1 -Preview
```

The preview lists the WinUtil selections and the driver steps, then exits before downloading tools or changing settings. Use `.\install.ps1 -Mode Windows -Preview` to see just the Windows list. Compare the entries with [the preset](winutil.json) and review the effects below.

If you prefer the one-line preview, [review the current script](https://github.com/yandleyick/CandlestickDebloat/blob/main/install.ps1) first. This command fetches the launcher from the main branch and runs its preview.

```powershell
& ([scriptblock]::Create((Invoke-RestMethod 'https://raw.githubusercontent.com/yandleyick/CandlestickDebloat/main/install.ps1'))) -Preview
```

## Before applying the Windows preset

Back up important files, finish syncing OneDrive, and record any NVIDIA profiles you want to recreate. Run a repeatable game replay or benchmark with your usual settings. Record average FPS and 1% lows if available. Repeat under the same conditions after setup to see the result on your own PC.

**Check these effects before typing APPLY.** This preset can start decrypting the Windows drive with BitLocker. It removes OneDrive and Edge, disables Windows search indexing, blocks listed Adobe activation and telemetry domains, and suppresses warnings when opening unsigned RDP files. It disables notifications and the taskbar calendar flyout. The date, time and time-zone setting is excluded.

WinUtil runs the selected tweaks under release **26.11.13**, including its restore-point action. Some changes, such as file cleanup, need a separate backup for recovery. If WinUtil reports an error, read its log in `%LOCALAPPDATA%\WinUtil\logs` before retrying. Completed changes can persist after a later step fails. [WinUtil release](https://github.com/ChrisTitusTech/winutil/releases/tag/26.11.13) · [WinUtil automation](https://winutil.christitus.com/guides/automation/)

<details>
<summary>All 35 selected WinUtil checkboxes</summary>

- Restore Point - Create
- Activity History - Disable
- ConsumerFeatures - Disable
- File Explorer Automatic Folder Discovery - Disable
- Windows Platform Binary Table (WPBT) - Disable
- Location Tracking - Disable
- Services - Set to Manual
- Telemetry - Disable
- Delivery Optimization - Disable
- Temporary Files - Remove
- End Task With Right Click - Enable
- Microsoft Store Recommended Search Results - Disable
- Start Menu Previous Layout - Enable
- Widgets - Remove
- Microsoft OneDrive - Remove
- Windows AI - Disable And Remove
- Right-Click Menu Previous Layout - Enable
- Razer Software Auto-Install - Disable
- RDP Unsigned File Warnings - Disable
- Microsoft Edge - Remove
- Microsoft Edge - Debloat
- Logitech Download Assistant Auto-Install - Disable
- File Explorer Home and Gallery - Disable
- Brave Browser - Debloat
- Background Apps - Disable
- Adobe URL Block List - Enable
- Windows Search Indexing - Disable
- Visual Effects - Set to Best Performance
- System Tray Notifications & Calendar - Disable
- svchost.exe Splitting - Disable
- Storage Sense - Disable
- Hibernation - Disable
- BitLocker - Disable
- Prevent Device Companion Apps
- Disk Cleanup - Run

</details>

The standalone preset can also be imported into WinUtil 26.11.13. [Download winutil.json](winutil.json)

## Run CandlestickDebloat

If you decide to apply a stage, open **64-bit PowerShell as administrator** in the extracted folder. Choose one command. Check the printed selections, then type **APPLY** to start or press **Enter** to exit.

| Command | What runs |
| --- | --- |
| `.\install.ps1 -Mode Windows` | Apply all 35 selected WinUtil tweaks. |
| `.\install.ps1 -Mode PrepareDriver` | Prepare the package and stop at NVCleanstall’s **Install** screen. |
| `.\install.ps1 -Mode Nvidia` | Prepare the package and open NVIDIA’s interactive installer. |
| `.\install.ps1` | Run the Windows stage, then the driver stage on a PC with a detected NVIDIA adapter. |

After a change, repeat the same replay or benchmark at the same resolution and graphics settings. Compare the average FPS and 1% lows against your baseline.

## NVIDIA driver

1. The launcher checks for an NVIDIA PCI display adapter, downloads **NVCleanstall 1.19.0** from TechPowerUp or reuses a matching copy in Downloads, and verifies its SHA-256. WinUtil and the NVIDIA helper are hash-checked as well.
2. It opens the wizard, selects the best driver for the detected hardware, and clicks **Recommended**. NVCleanstall decides which components go into the package for that desktop or laptop.
3. It selects **Disable Installer Telemetry & Advertising** and **Perform a Clean Installation**. The separate expert driver-telemetry modification stays off, as in my saved settings. A clean installation resets custom NVIDIA profiles.
4. The launcher opens NVIDIA’s interactive installer. Review the license and finish the vendor prompts. Restart if requested. Check your refresh rate, sound output and any capture feature you use, then run the same benchmark again.

If the wizard reports a download error or the launcher cannot recognize a control, read the message in the open wizard. Close it before retrying with `-Mode Nvidia`. On a PC without an NVIDIA display adapter, the combined command runs the Windows stage alone. [TechPowerUp NVCleanstall](https://www.techpowerup.com/nvcleanstall/)

## Credits

**Chris Titus Tech and the WinUtil contributors** built the Windows utility and its tweaks. **TechPowerUp** built NVCleanstall and its hardware-specific Recommended preset. All credit for those tools belongs to their authors. [Chris Titus Tech’s WinUtil](https://github.com/ChrisTitusTech/winutil) · [TechPowerUp’s NVCleanstall](https://www.techpowerup.com/nvcleanstall/)

[kephrii.com/guides](https://kephrii.com/guides)

Huge thank you to Kephrii for the inspo. Seeing you put your own PC tweaks out there made me want to show people exactly what I tick on mine. I appreciate the time you put into writing it all down and sharing it with the community. Much love, man.
