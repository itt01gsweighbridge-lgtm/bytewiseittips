---
title: "VCRUNTIME140.dll or MSVCP140.dll Missing? How to Fix It"
description: "Fix 'VCRUNTIME140.dll was not found' and similar DLL errors in Windows 11 by installing or repairing Microsoft's Visual C++ Redistributable the safe way."
date: 2026-12-05
category: software
keywords: [vcruntime140.dll, msvcp140.dll, dll missing, visual c++ redistributable, windows 11, app won't start, vc_redist]
relatedSlugs: [install-software-safely-windows, uninstall-stubborn-programs, repair-windows-sfc-dism]
faq:
  - q: "Should I download the missing DLL file from a DLL website?"
    a: "No. Single DLL files from third-party download sites can be the wrong version, the wrong architecture or even malware, and they won't be kept up to date. Microsoft says to install Visual C++ Redistributable packages only from a Microsoft site and only if they are signed by Microsoft."
  - q: "Do I need both the x86 and x64 versions?"
    a: "Often, yes. Microsoft states that the redistributable's architecture must match the app's. A 32-bit program needs the x86 package even on 64-bit Windows, so if you run a mix of older and newer apps, installing both x64 and x86 is a sensible fix."
  - q: "Can I remove the many Visual C++ entries in my installed apps list?"
    a: "It's best to leave them. Different programs may rely on different versions, such as 2010 or 2013, and removing one can stop an app from starting. They take up little space."
  - q: "Which download do I need for an ARM-based Windows laptop?"
    a: "Microsoft provides an ARM64 package. It also notes that the x64 package contains both ARM64 and x64 files, so installing x64 on an ARM64 device covers both. Add the x86 package if you also run 32-bit apps."
references:
  - title: "Microsoft Learn – Microsoft Visual C++ Redistributable latest supported downloads"
    url: "https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist"
  - title: "Microsoft Learn – Troubleshoot Visual C++ Redistributable installation problems"
    url: "https://learn.microsoft.com/en-us/cpp/windows/troubleshoot-vc-redistributable-installation-issues"
  - title: "Microsoft Learn – Microsoft C++ Build Tools, Redistributable, and runtime libraries FAQ"
    url: "https://learn.microsoft.com/en-us/lifecycle/faq/visual-c-faq"
---

You double-click a game, a photo editor or a business app and, instead of opening, Windows shows a message such as *“The code execution cannot proceed because VCRUNTIME140.dll was not found”* or *“The program can’t start because MSVCP140.dll is missing from your computer.”* Reinstalling the app often suggests itself, but the real cause is usually a small Microsoft component the app depends on.

This guide explains what these files are, then walks through the fixes from the safest and quickest to the more involved. Most people are sorted by step 2.

## What these DLL errors mean

A DLL (dynamic-link library) is a file of shared code that many programs can use. Apps written in C or C++ with Microsoft’s development tools rely on the **Microsoft Visual C++ Redistributable** – a free package that installs these runtime libraries into Windows. If the package is missing, damaged or older than the app expects, the app can’t start and Windows names the file it couldn’t load.

The file name tells you which package the app needs:

| Missing file | Package to install |
|---|---|
| `VCRUNTIME140.dll`, `VCRUNTIME140_1.dll`, `MSVCP140.dll`, `MSVCP140_1.dll` | Latest supported **Visual C++ v14** Redistributable |
| `MSVCR120.dll`, `MSVCP120.dll` | Visual C++ 2013 |
| `MSVCR110.dll`, `MSVCP110.dll` | Visual C++ 2012 |
| `MSVCR100.dll`, `MSVCP100.dll` | Visual C++ 2010 |

The “140” files are by far the most common. Microsoft explains that apps built with Visual Studio 2015, 2017, 2019, 2022 and 2026 all work with the latest v14 redistributable, so one current package covers a very wide range of software.

> **Do not download single DLL files from “DLL fixer” websites.** Copying a stray DLL into a folder can introduce malware, the wrong version or the wrong architecture, and it will never receive security updates. Microsoft’s own guidance is to install Visual C++ Redistributable packages only from a Microsoft site, and only ones signed by Microsoft.

## Step 1: Restart and check Windows Update

It sounds basic, but a pending update or a half-finished installation can leave files locked or out of date.

1. Save your work and **restart** the PC (choose *Restart*, not *Shut down*).
2. Open **Settings › Windows Update** and select **Check for updates**. Install anything offered and restart again if asked.

Microsoft’s troubleshooting guide notes that outdated system components can occasionally stop the redistributable from installing, and recommends installing all pending updates and rebooting. If Windows Update itself is stuck, see our guide to [fixing a stuck Windows Update](/articles/windows-update-stuck-fix/).

## Step 2: Install the latest Visual C++ Redistributable

This is the fix for most `VCRUNTIME140.dll` and `MSVCP140.dll` errors.

1. Go to Microsoft’s **Latest supported Visual C++ Redistributable downloads** page on Microsoft Learn (linked in the sources below).
2. Under *Visual C++ v14 Redistributable*, download the package that matches your apps:
   - **X64** – for 64-bit apps on a standard 64-bit PC.
   - **X86** – for 32-bit apps. These still run on 64-bit Windows and need the x86 package.
   - **ARM64** – for ARM-based Windows devices.
3. Run the downloaded `vc_redist` file, accept the licence terms and select **Install**. Approve the administrator prompt.
4. Restart the PC and try the app again.

Microsoft states that the redistributable’s architecture **must match the app’s** target architecture. Because you can’t always tell whether an app is 32-bit or 64-bit, installing **both x64 and x86** on a 64-bit PC is a quick, harmless way to cover both cases. On an ARM64 device, Microsoft notes that the x64 package includes both ARM64 and x64 files.

If you’re not sure whether your Windows is 64-bit or ARM-based, our guide to [checking your PC’s specs](/articles/check-pc-specs-windows-11/) shows where to look (**Settings › System › About › System type**).

## Step 3: Repair an existing installation

If the installer says a version is already installed, or the error came back after an update, the installed package may be damaged.

1. Open **Settings › Apps › Installed apps**.
2. Search for **Visual C++** to list the installed redistributables.
3. Select the **⋯** menu next to the relevant entry (for 140 errors, the newest *v14* or *2015–2022* entry), choose **Modify**, then **Repair** if it’s offered.
4. Restart when it finishes.

Alternatively, run the latest `vc_redist` installer you downloaded in step 2 – when the same version is already present it typically offers **Repair** instead of Install.

> **Leave the other Visual C++ entries alone.** It’s normal to see many versions (2008, 2010, 2013 and so on). Different programs depend on different ones, so uninstalling them to “tidy up” can break other apps.

## Step 4: Install the older version an app asks for

If the missing file has a lower number, such as `MSVCR120.dll` or `MSVCR100.dll`, the app was built with an older toolset and needs that specific older package. The latest v14 download won’t provide these files.

Microsoft’s downloads page lists links for the 2013, 2012, 2010 and 2008 redistributables further down. Microsoft’s lifecycle FAQ confirms these older versions are **no longer supported** and don’t receive general updates, so install them only when a program you trust specifically needs them. Better still, check whether the software publisher offers a newer version of the app.

## Step 5: Fix installer errors

If the redistributable itself refuses to install, Microsoft’s troubleshooting guide covers the most common error codes:

- **Error 5 (access denied):** right-click the installer and choose **Run as administrator**.
- **Error 32 (file is locked):** close running programs, then restart the PC and try again.
- **Error 1603 (generic failure):** the code alone doesn’t explain the cause; work through the steps above, then collect logs as described in Microsoft’s guide.

> **Caution:** Microsoft suggests that security software can sometimes block the installer and that temporarily turning off real-time protection may help. Only do this with a file you downloaded from Microsoft, keep it as short as possible, and **turn protection back on immediately** afterwards. On a work or school PC, ask your IT team instead.

## Step 6: Reinstall the app

Many programs bundle the exact redistributable they need and install it during setup. If the error persists, uninstall the app, restart, then download a fresh copy from the publisher’s official website and reinstall it. If the app won’t uninstall cleanly, our guide to [removing stubborn programs](/articles/uninstall-stubborn-programs/) can help, and our advice on [installing software safely](/articles/install-software-safely-windows/) explains how to avoid fake download sites. Games stores and launchers often have a *verify* or *repair files* option that does a similar job.

## Step 7: Check for wider system problems

If several apps fail with DLL errors, or the redistributable reinstalls but nothing changes, the problem may be broader:

- Open **Windows Security › Virus & threat protection › Protection history** to check whether a file was quarantined. If you suspect an infection, follow our guide to [removing malware with Windows Defender](/articles/remove-malware-windows-11-defender/).
- Run Windows’ built-in repair tools, DISM and SFC, as described in our guide to [repairing corrupted system files](/articles/repair-windows-sfc-dism/):

```
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Run these in **Terminal (Admin)** and restart when they finish.

## Conclusion

A “VCRUNTIME140.dll was not found” or “MSVCP140.dll is missing” message almost always means the Microsoft Visual C++ Redistributable needs installing or repairing. Restart and update Windows, install the latest v14 package from Microsoft (both x64 and x86 on most PCs), and repair it if it’s already there. Only reach for older packages, app reinstalls or system repairs if the simple fix doesn’t work – and never patch the problem with a DLL downloaded from an unofficial website.
