---
title: "How to Map a Network Drive in Windows 11 (and Fix Common Errors)"
description: "Map a shared folder or NAS to a drive letter in Windows 11 using File Explorer, net use or PowerShell, then fix drives that won't connect or reconnect."
date: 2026-12-26
category: it-tutorials
keywords: [map network drive, windows 11, net use, new-psdrive, nas, shared folder, smb, unc path]
relatedSlugs: [find-ip-and-mac-address, network-troubleshooting-commands, 3-2-1-backup-rule]
faq:
  - q: "What is the difference between a mapped drive and a shortcut to a network folder?"
    a: "A mapped drive gives the shared folder its own drive letter, such as Z:, under This PC. Older programs and scripts that expect a drive letter can then use it like a local disk. A shortcut simply opens the folder's network path and does not give it a drive letter."
  - q: "Why can't I see my mapped drive when I run a program as administrator?"
    a: "Mapped drives belong to the user session that created them. Microsoft notes that drives created with one set of credentials, including a normal (non-elevated) session, are not visible in sessions that use different credentials, such as an elevated administrator window. Map the drive again inside that session or use the full network path instead."
  - q: "Should I enable insecure guest logons to reach my old NAS?"
    a: "Microsoft recommends against it, because guest logons are open to adversary-in-the-middle attacks. Create a user account with a password on the NAS, update its firmware, and connect with those credentials instead. If the device only supports guest access, Microsoft's advice is to upgrade or replace it."
references:
  - title: "Microsoft Support – File sharing over a network in Windows"
    url: "https://support.microsoft.com/en-us/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows"
  - title: "Microsoft Learn – Net use command reference"
    url: "https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/gg651155(v=ws.11)"
  - title: "Microsoft Learn – New-PSDrive (PowerShell)"
    url: "https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-psdrive?view=powershell-7.6"
  - title: "Microsoft Learn – SMB security hardening in Windows Server and Windows Client"
    url: "https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening"
---

If you keep files on a shared folder at work, on another PC at home or on a network storage box (NAS), typing its network path every time soon gets tedious. Mapping the share to a drive letter puts it under **This PC** alongside your local drives, so you can open, save and back up files there as if it were a disk inside your computer.

This guide shows three ways to map a network drive in Windows 11 – File Explorer, Command Prompt and PowerShell – and then explains how to remove a mapping and fix the most common reasons a drive won't connect. The File Explorer method is all most people need; the command-line options are useful for IT staff and scripts.

## Step 1: Find the network path and your login details

Before you start, you need two things:

- **The network path** of the shared folder. Windows uses UNC paths, which start with two backslashes, then the computer name (or its IP address), then the share name. For example:

```
\\OFFICE-PC\Documents
\\192.168.1.20\Backups
```

- **A username and password** that the other computer or NAS accepts, if it is not the same account you use to sign in to Windows.

If you don't know the device's name, check its admin page or ask whoever set it up. Using the IP address works too – our guide to [finding IP and MAC addresses](/articles/find-ip-and-mac-address/) explains how to look one up. Before going further, it's worth confirming the device answers on the network:

```
ping 192.168.1.20
```

If the ping fails, fix the connection first: the [network troubleshooting commands](/articles/network-troubleshooting-commands/) guide walks through `ping`, `ipconfig` and friends.

## Step 2: Map the drive in File Explorer

This is the method Microsoft documents for Windows 11, and it changes nothing except adding the drive letter.

1. Open **File Explorer** from the taskbar or Start menu, or press **Windows logo key + E**.
2. Select **This PC** in the left pane.
3. On the command bar, select **More** (the three dots), then **Map network drive**. If you don't see it there, right-click **This PC** in the left pane instead.
4. In the **Drive** list, choose a letter. Any free letter is fine; many people pick one from the end of the alphabet, such as Z:, so it never clashes with USB sticks.
5. In the **Folder** box, type the network path from Step 1, or select **Browse** to find it.
6. Tick **Reconnect at sign-in** if you want the drive back every time you log on.
7. If the share needs a different account from your Windows one, tick **Connect using different credentials**.
8. Select **Finish**, and enter the username and password if prompted.

The drive now appears under **This PC** with the letter you chose. If File Explorer shows a banner saying network discovery is turned off when you try to browse, select the banner and choose **Turn on network discovery and file sharing** – on a home or work network you trust only, not public Wi-Fi.

## Step 3: Map the drive with Command Prompt (net use)

The `net use` command does the same job from Command Prompt, which is handy for scripts or when you need to map the same drive on several PCs. Open Command Prompt as your normal user (not as administrator – see the troubleshooting section) and run:

```
net use Z: \\OFFICE-PC\Documents /persistent:yes
```

`/persistent:yes` restores the connection at your next sign-in. To connect with a different account and be asked for the password rather than typing it on screen, add `/user` and an asterisk:

```
net use Z: \\192.168.1.20\Backups * /user:NAS-USER /persistent:yes
```

Typing `*` instead of a drive letter assigns the next available letter automatically. Running `net use` on its own lists your current connections.

## Step 4: Map the drive with PowerShell (New-PSDrive)

In PowerShell, `New-PSDrive` with the `-Persist` parameter creates a normal Windows mapped drive that also shows up in File Explorer. Microsoft's rules for `-Persist` are simple: the name must be a drive letter, the root must be a UNC path to a different computer, and the provider must be FileSystem.

```
$cred = Get-Credential
New-PSDrive -Name "Z" -PSProvider "FileSystem" -Root "\\OFFICE-PC\Documents" -Persist -Credential $cred
```

Leave out the two credential parts if your Windows account already has access. If you run this inside a script, add `-Scope Global` so the drive isn't removed when the script finishes.

## Step 5: Disconnect a mapped drive

When you no longer need a drive, removing the mapping is safe – it only deletes the drive letter, not the files on the server.

- **File Explorer:** right-click the drive under **This PC** and choose **Disconnect**.
- **Command Prompt:**

```
net use Z: /delete
```

- **PowerShell:**

```
Remove-PSDrive -Name "Z"
```

> **Careful with wildcards.** `net use * /delete` cancels *all* of your network connections at once, not just one drive. Use the specific letter unless that is really what you want.

## Step 6: Fix a drive that won't connect

Work through these checks in order:

**The path is wrong or the device is unreachable.** Paste the UNC path into the File Explorer address bar. If it doesn't open there, the mapping won't work either. Double-check the share name, and try the IP address instead of the computer name.

**Network discovery or sharing is off.** On the computer that hosts the share, make sure the folder is actually shared and that network discovery and file sharing are turned on for that network.

**The drive vanishes in programs run as administrator.** Mapped drives belong to the user session that created them. Microsoft notes that drives made with one set of credentials aren't visible to sessions using different ones, so an elevated Command Prompt or installer may not see Z:. Map the drive in that session or use the full UNC path.

**An older NAS stopped working after a Windows update.** Windows 11 tightened file-sharing security. Windows 11 Pro no longer allows guest (passwordless) connections to shared folders by default, and from Windows 11 version 24H2 all SMB connections must be signed by default. Older or misconfigured NAS boxes that rely on guest access or don't support signing may then refuse to connect. The safe fix is on the NAS: update its firmware, create a user account with a password, and map the drive with those credentials (Step 2, point 7).

> **Warning:** You'll find guides online that tell you to enable "insecure guest logons" or turn off SMB signing. Microsoft recommends against this, because it exposes your files and credentials to interception on the network. If a device only supports guest access, Microsoft's advice is to upgrade or replace it.

## Conclusion

Mapping a network drive takes less than a minute in File Explorer: find the share's UNC path, pick a drive letter, tick **Reconnect at sign-in** and enter any credentials it needs. Use `net use` or `New-PSDrive` when you want to script the job. If the drive won't connect, test the path in the address bar first, then check sharing settings and, for older NAS devices, give them a proper user account rather than weakening Windows security. Once your drive is mapped, it also makes a convenient backup destination – just remember it should be one copy among several, as the [3-2-1 backup rule](/articles/3-2-1-backup-rule/) explains.
