---
title: "Blue Screen Error in Windows 11? How to Fix Stop Code Crashes"
description: "Fix blue screen (BSOD) stop code errors in Windows 11: note the stop code, remove new hardware, use safe mode, update drivers, free space and restore Windows."
date: 2026-12-28
category: windows
keywords: [blue screen windows 11, bsod fix, stop code error, windows 11 keeps crashing, unexpected restart, memory_management stop code, safe mode windows 11]
relatedSlugs: [repair-windows-sfc-dism, free-up-disk-space-windows-11, windows-update-stuck-fix]
faq:
  - q: "What is a stop code in Windows 11?"
    a: "A stop code is the short message shown at the bottom of the blue screen, such as MEMORY_MANAGEMENT or PAGE_FAULT_IN_NONPAGED_AREA. It names the type of failure that made Windows stop to protect itself. Write it down or take a photo of it, because it points you towards the cause and is what support staff will ask for."
  - q: "I had one blue screen and Windows restarted normally. Do I need to do anything?"
    a: "Usually not. Microsoft says most blue screen problems are resolved by the automatic restart. Keep using the PC and install any pending updates. Only work through the troubleshooting steps if the same stop code keeps coming back."
  - q: "Will System Restore or uninstalling an update delete my files?"
    a: "No. According to Microsoft, System Restore rolls back system files and settings but keeps your personal files, and uninstalling an update doesn't affect your files or apps. Reset this PC is different: it reinstalls Windows, so back up your files before you use it, even if you choose to keep them."
  - q: "Can a blue screen mean my hardware is failing?"
    a: "It can, but it's less common than a driver problem. Microsoft's analysis attributes most crashes to third-party driver code and a smaller share to hardware. If crashes continue after a clean reinstall of Windows, or the stop code mentions memory or disk errors, run your PC manufacturer's hardware diagnostics or get the machine checked."
references:
  - title: "Microsoft Support – Troubleshooting Windows unexpected restarts and stop code errors"
    url: "https://support.microsoft.com/en-us/windows/resolving-blue-screen-errors-in-windows-60b01860-58f2-be66-7516-5c45a66ae3c6"
  - title: "Microsoft Learn – Advanced troubleshooting for stop code errors"
    url: "https://learn.microsoft.com/en-US/troubleshoot/windows-client/performance/stop-error-or-blue-screen-error-troubleshooting"
  - title: "Microsoft Support – Windows Recovery Environment"
    url: "https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-recovery-environment"
  - title: "Microsoft Support – Recovery options in Windows"
    url: "https://support.microsoft.com/en-us/windows/recovery-options-in-windows-31ce2444-7de3-818c-d626-e3b5a3024da5"
---

You're in the middle of something when the screen suddenly changes to a full-screen error message, and Windows 11 restarts on its own. This is a **stop code error**, also called a bug check or, most famously, the Blue Screen of Death (BSOD). It looks alarming, but it's Windows protecting itself: when a driver, a piece of hardware or some software does something that could damage the system or your data, Windows stops everything and restarts.

A single blue screen is rarely a cause for concern. Microsoft notes that most cases are resolved by the automatic restart. If the same error keeps returning, though, the steps below will help you track down the cause. They're based on Microsoft's official troubleshooting guidance and ordered from the safest checks to the bigger fixes.

## Step 1: Write down the stop code

Before you do anything else, capture the details. At the bottom of the blue screen you'll see a **stop code** such as `MEMORY_MANAGEMENT`, `PAGE_FAULT_IN_NONPAGED_AREA` or `DPC_WATCHDOG_VIOLATION`. Sometimes a file name is shown too, often ending in `.sys`, which is usually a driver.

The screen may only stay up for a few seconds, so take a photo with your phone if you can. The stop code is the single most useful clue you have: you can search for it on Microsoft's website, and anyone helping you – your IT team or a repair shop – will ask for it.

Also think about what changed just before the crashes started. A new printer, graphics card or USB device, a new app or a recent update are all strong suspects.

## Step 2: Remove any new hardware

Microsoft's first recommendation is to remove hardware you've recently added. Shut the PC down, disconnect the new device – an external drive, docking station, memory module or anything else – and start it up again.

While the PC is off, unplug any non-essential accessories too, leaving just the keyboard, mouse and screen. If the crashes stop, reconnect devices one at a time over the following days until the problem returns. The last device you connected is probably the culprit, and it may simply need an updated driver from its manufacturer.

## Step 3: Start in safe mode if Windows keeps restarting

If the PC crashes so often that you can't work through the remaining steps, start it in **safe mode**. Safe mode loads Windows with a minimal set of drivers, so a faulty third-party driver usually can't load and crash the system.

If Windows still starts:

1. Go to **Start › Settings › System › Recovery**.
2. Next to **Advanced startup**, select **Restart now**.
3. When the blue options screen appears, choose **Troubleshoot › Advanced options › Startup Settings › Restart**.
4. After the restart, press **4** for Safe Mode, or **5** for Safe Mode with Networking if you need to download a driver.

You can also hold down **Shift** while you select **Power › Restart** on the Start menu or sign-in screen.

If Windows won't start at all, it should open the Windows Recovery Environment (Windows RE) automatically after failing to start several times. Microsoft also describes forcing it: switch on the PC and hold the power button to turn it off as soon as the logo appears, do this twice, and on the third start you should see **Automatic Repair**. Select **Advanced options** to reach the same menus. If your PC is encrypted with BitLocker, you may need your recovery key.

To leave safe mode, simply restart the PC.

## Step 4: Check Device Manager and fix problem drivers

Microsoft's analysis attributes the large majority of stop code crashes to third-party driver code, so drivers are the most likely cause.

1. Right-click the **Start** button and select **Device Manager**.
2. Look for any device with a yellow exclamation mark.
3. Right-click it and select **Update driver › Search automatically for drivers**.
4. If that doesn't help, download the latest driver from the device or PC manufacturer's support website.

If the crashes started straight after a driver update, roll it back instead: right-click the device, select **Properties**, open the **Driver** tab and choose **Roll Back Driver** (only available if an older driver is stored). As a last resort for a non-essential device, you can disable or uninstall it.

**Warning:** don't use "driver updater" tools from adverts or pop-ups. Get drivers only from Windows Update or the hardware manufacturer.

## Step 5: Make sure you have enough free disk space

Windows needs working space on the system drive. Microsoft recommends keeping roughly **10–15% of the drive free**. Open **File Explorer › This PC** and check the bar under your C: drive. If it's nearly full, follow our guide to [freeing up disk space in Windows 11](/articles/free-up-disk-space-windows-11/).

## Step 6: Install the latest Windows updates

Updates include fixes for known crash causes, as well as updated drivers.

1. Go to **Start › Settings › Windows Update**.
2. Select **Check for updates** and install everything offered.
3. Restart the PC.

Microsoft's advanced guidance also recommends making sure your PC's BIOS or UEFI firmware is up to date – check your PC manufacturer's support page and follow its instructions carefully. If updates won't install, see [how to fix Windows Update when it's stuck](/articles/windows-update-stuck-fix/).

## Step 7: Check for malware and damaged system files

Microsoft lists an antivirus scan among its general troubleshooting steps. Run a full scan with Microsoft Defender – our guide to [removing malware with Microsoft Defender](/articles/remove-malware-windows-11-defender/) explains how, including the offline scan.

Damaged Windows files can also cause crashes. Open **Terminal (Admin)** from the Start button's right-click menu and run these two commands, one after the other:

```text
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Our guide to [repairing Windows with SFC and DISM](/articles/repair-windows-sfc-dism/) explains what the results mean. For stop codes that point to the disk, such as `NTFS_FILE_SYSTEM`, Microsoft also suggests checking the drive for errors. This command checks the C: drive and asks to run at the next restart:

```text
chkdsk C: /f /r
```

A full scan with `/r` can take a long time on a large drive, so plug a laptop in first.

## Step 8: Undo recent changes with System Restore or by removing an update

If the crashes began after an update, a new app or a driver change, roll Windows back. Both options below are in Windows RE (see Step 3) under **Troubleshoot › Advanced options**:

- **Uninstall Updates** removes a recent Windows update. Microsoft says your files and apps are not affected, although some updates can't be uninstalled.
- **System Restore** returns system files and settings to an earlier restore point. Your personal files are kept, but system changes made after that point are undone.

## Step 9: Reset or reinstall Windows as a last resort

If nothing has helped, Windows RE also offers **Reset this PC** under **Troubleshoot**. You can choose to keep your personal files or remove everything.

**Warning:** back up your important files before resetting, even if you plan to keep them – see our [3-2-1 backup guide](/articles/3-2-1-backup-rule/).

If blue screens continue after a reset, the problem is very likely hardware, such as failing memory or a failing drive. Run the hardware and memory tests supplied by your PC manufacturer, or have the machine checked by a repair service. On a work device, contact your IT team before trying the bigger steps, as they may have tools to analyse crash dump files.

## Conclusion

A blue screen is Windows stopping to protect itself, and one-off crashes usually fix themselves with a restart. When they keep happening, write down the stop code, think about what changed, remove new hardware and use safe mode if you need to. Fix drivers in Device Manager, free up space and install updates, then scan for malware and repair system files. If the crashes still won't stop, undo recent changes with Uninstall Updates or System Restore, and keep Reset this PC for last. Most stop code problems are solved well before that point.
