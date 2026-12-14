---
title: "Low Disk Space in Windows 11? How to Free Up Space on Drive C"
description: "C: drive almost full? Free up space in Windows 11 safely with Cleanup recommendations, Storage Sense, OneDrive and built-in tools – no third-party cleaners needed."
date: 2026-12-14
category: windows
videos: ["jyglXnSi5UE"]
keywords: [windows 11, low disk space, free up space, storage sense, cleanup recommendations, c drive full, winsxs]
relatedSlugs: [windows-11-slow-startup-fixes, windows-update-stuck-fix, upgrade-laptop-to-ssd]
faq:
  - q: "How much free space does Windows 11 need?"
    a: "Microsoft says feature updates typically need 6 GB to 11 GB or more of free space, and monthly quality updates typically need 2 GB to 3 GB or more. Keeping comfortably more than that free gives Windows room for updates, temporary files and virtual memory."
  - q: "Can I delete the WinSxS folder to save space?"
    a: "No. Microsoft warns that deleting the WinSxS folder or files inside it may severely damage Windows, stop the PC from booting and make it impossible to update. Use the built-in component cleanup or DISM command instead."
  - q: "Is it safe to delete Previous Windows installation(s)?"
    a: "Yes, if your PC is working well after an upgrade. Be aware that removing it can't be undone and takes away the option to go back to your previous version of Windows."
  - q: "Do I need a third-party cleaner app?"
    a: "For most people, no. Windows 11 includes Cleanup recommendations, Storage Sense and temporary file removal, which cover the same ground without the risk of an over-aggressive cleaner deleting something important."
references:
  - title: "Microsoft Support – Free up drive space in Windows"
    url: "https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/free-up-drive-space-in-windows"
  - title: "Microsoft Support – Manage drive space with Storage Sense"
    url: "https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/manage-drive-space-with-storage-sense"
  - title: "Microsoft Support – Free up space for Windows updates"
    url: "https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/free-up-space-for-windows-updates"
  - title: "Microsoft Learn – Clean up the WinSxS folder"
    url: "https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder?view=windows-11"
---

A nearly full C: drive causes more problems than a red bar in File Explorer. Windows updates fail to install, apps refuse to save files, and the whole PC can feel sluggish because Windows has little room left for temporary files and virtual memory. The good news is that Windows 11 has everything you need to reclaim space safely, without installing a "cleaner" app.

This guide starts with the steps that can't harm anything and finishes with the ones that need more care. Check your free space after each step – you may not need to go any further.

## First, check how much space you have

Open **File Explorer** and select **This PC**. Your drives appear under **Devices and drives**, each with a bar showing how full it is. For a more detailed breakdown, open **Settings › System › Storage**, which shows how much space apps, temporary files, documents and other categories are using.

How much do you need? Microsoft says feature updates typically need **6 GB – 11 GB or more** free and monthly quality updates typically need **2 GB – 3 GB or more**. If you have less than that, updates are likely to fail – a common cause of the problems covered in our guide to [fixing Windows Update when it's stuck](/articles/windows-update-stuck-fix/).

## 1. Empty the Recycle Bin

Files you delete in File Explorer go to the Recycle Bin and still take up space until it's emptied. Open the Recycle Bin from the desktop, check there's nothing you want back, then right-click it and choose **Empty Recycle Bin**. It sounds obvious, but it's easy to forget – especially after deleting large videos.

## 2. Use Cleanup recommendations

Windows 11 can suggest what to remove for you.

1. Open **Settings › System › Storage › Cleanup recommendations**.
2. Review each section: **Temporary files**, **Large or unused files**, **Files synced to the cloud** and **Unused apps**.
3. Tick only the items you're sure you don't need, then select **Clean up** for that section.

Take care with **Large or unused files**: Windows lists them because of their size or age, not because they're unimportant. A large file you haven't opened for months might still be your only copy of family videos.

## 3. Remove temporary files

Temporary files are created by Windows, updates and apps, and many are no longer needed. Go to **Settings › System › Storage › Temporary files**. Windows scans and lists categories such as Windows Update cleanup, thumbnails and temporary internet files, with the space each uses.

Read the list before you remove anything. In particular, the **Downloads** category, where shown, deletes the contents of your Downloads folder – leave it unticked unless you've already checked that folder. When you're happy with your selection, select **Remove files**.

## 4. Turn on Storage Sense

Storage Sense is off by default, but it can keep space free automatically from now on.

1. Open **Settings › System › Storage** and set **Storage Sense** to **On**.
2. Select **Storage Sense** to open its settings.
3. Under **Run Storage Sense**, choose how often it runs.
4. Choose how long files stay in the Recycle Bin before deletion, and whether files in Downloads that haven't been opened for a set period should be deleted.

If you use OneDrive, Storage Sense can also make files you haven't opened for a while **online-only**. They stay safely in OneDrive and download again when you open them; files marked **Always keep on this device** are never touched. Note that Storage Sense only works on the system drive and only runs when you're signed in.

## 5. Find and move large personal files

Your own files are often the biggest users of space – especially **Videos**, **Pictures**, **Music** and **Downloads**. To find the biggest ones, open a folder in File Explorer, select **View › Details**, then right-click an empty area and choose **Sort by › Size**.

Large files you want to keep but don't use every day can be moved to an external USB drive or SD card. Before deleting anything from your PC, make sure it exists in at least one other place – our [3-2-1 backup guide](/articles/3-2-1-backup-rule/) explains a simple, reliable approach.

You can also tell Windows to save new content to another drive in future: **Settings › System › Storage › Advanced storage settings › Where new content is saved**.

If you prefer a scripted view of which folders are largest, the video above shows how to find what's using the space with PowerShell and Python.

## 6. Use OneDrive Files On-Demand

If your documents and photos are backed up to OneDrive, Files On-Demand lets you keep them visible in File Explorer without storing a full copy on your PC. Right-click a folder in your OneDrive folder and choose **Free up space** to make its files online-only. They download again when you open them, so you need an internet connection to access them. If OneDrive isn't syncing properly, fix that first – see our guide to [OneDrive sync problems](/articles/onedrive-not-syncing/).

## 7. Uninstall apps you no longer use

Games and creative software can take tens of gigabytes. Go to **Settings › Apps › Installed apps**, open the sort menu and choose to sort by size, then uninstall anything you no longer need using the **…** menu next to each app. If an app refuses to uninstall, our guide to [removing programs that won't uninstall](/articles/uninstall-stubborn-programs/) can help.

While you're in Settings, Microsoft also suggests removing unused **Optional features** (**Settings › Apps › Optional features**) and language packs you don't use (**Settings › Time & language › Language & region**).

## 8. Remove the previous Windows installation (with care)

After a major Windows upgrade, a copy of your previous installation (the *Windows.old* folder) is kept for a short time so you can go back. It can be large.

> **Warning:** Removing it can't be undone. Once it's gone, you can no longer roll back to your previous version of Windows. Only do this if your PC is working well after the upgrade.

Go to **Settings › System › Storage › Temporary files**, tick **Previous Windows installation(s)** and select **Remove files**.

## 9. Clean up old update components (advanced)

Windows keeps older versions of system components in the **WinSxS** folder so that updates can be uninstalled. Windows cleans this up automatically over time, but you can run the clean-up yourself.

> **Warning:** Never delete the WinSxS folder or files inside it manually. Microsoft warns this may severely damage your system so that the PC won't boot or can't be updated.

Open **Terminal (Admin)** or Command Prompt as administrator and run:

```
Dism.exe /online /Cleanup-Image /StartComponentCleanup
```

This removes superseded component versions immediately. There's also a more aggressive option:

```
Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase
```

Only use `/ResetBase` if your PC is stable: after it completes, **existing updates can no longer be uninstalled** (future updates are unaffected). Both commands can take a while, so let them finish without interrupting.

## When cleaning up isn't enough

If you've worked through these steps and the drive fills up again quickly, the drive may simply be too small for how you use your PC. Check your drive size in **Settings › System › Storage › Advanced storage settings › Disks & volumes**, or see our guide to [checking your PC specs](/articles/check-pc-specs-windows-11/). Replacing a small drive with a larger SSD is often a straightforward upgrade – our [laptop SSD upgrade guide](/articles/upgrade-laptop-to-ssd/) walks through it. Space that disappears very quickly for no obvious reason is also worth a malware scan with Windows Security.

## Conclusion

Most full C: drives can be fixed in a few minutes with the Recycle Bin, Cleanup recommendations and temporary file removal. Turning on Storage Sense keeps the problem from coming back, and moving large personal files to an external drive or OneDrive frees the most space of all. Leave the advanced steps – removing the old Windows installation and cleaning up update components – until last, and avoid third-party "registry cleaners" and manual deletion in system folders, which can cause far bigger problems than a full drive.
