---
title: "How to Find Your Saved Wi-Fi Password in Windows 11"
description: "Forgotten your Wi-Fi password? See it in Windows 11 Settings, list every saved network with netsh, and recover old passwords safely, step by step."
date: 2026-12-11
category: networking
keywords: [wifi password, windows 11, saved networks, netsh wlan, network security key, forgot wifi password]
relatedSlugs: [network-troubleshooting-commands, wifi-connected-no-internet, wifi-keeps-disconnecting-windows-11]
faq:
  - q: "Can I see the Wi-Fi password for a network I'm not connected to right now?"
    a: "Yes, as long as Windows has saved it. Open Settings › Network & internet › Wi-Fi › Manage known networks, select the network and choose Show next to Wi-Fi network password. You can also export the saved profile with netsh from an administrator terminal."
  - q: "Why is there no Show button or no password for some networks?"
    a: "Work and school networks that sign you in with a username and password (WPA2/WPA3-Enterprise) don't store a single shared password you can display. Your organisation may also block the option on managed PCs, and older Windows 11 builds lay the screen out slightly differently, so update Windows or use the netsh method."
  - q: "Is it safe to export Wi-Fi profiles with key=clear?"
    a: "The exported file contains the password in readable text, so anyone who opens it can join your network. Save it only to a folder you control, copy the password you need, then delete the file, and never email it or leave it on a shared drive."
references:
  - title: "Microsoft Support – Connect to a Wi-Fi network in Windows (includes Find your Wi-Fi network password)"
    url: "https://support.microsoft.com/en-us/windows/experience/connectivity-networking/connect-to-a-wi-fi-network-in-windows"
  - title: "Microsoft Learn – netsh wlan command reference"
    url: "https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan"
  - title: "Microsoft Learn – sharedKey (security) element of the WLAN profile schema"
    url: "https://learn.microsoft.com/en-us/windows/win32/nativewifi/wlan-profileschema-sharedkey-security-element"
---

A visitor asks for the Wi-Fi password, a new phone needs connecting, or you're setting up a printer – and nobody can remember what the password is. If a Windows 11 PC has joined that network before, the good news is that Windows has almost certainly saved the password, and you can view it in a few clicks.

This guide starts with the simplest method in Settings, then covers saved networks you aren't currently connected to, and finally the command-line method that works when the Settings option isn't available. We'll also cover how to handle the password safely once you've found it.

> **Only view passwords for networks you're entitled to use** – your own home network, or a work network where you have permission. On a company laptop, check your IT team's policy before exporting network settings.

## Before you start: what Windows can and can't show

Windows saves a separate **profile** for every Wi-Fi network you join. For ordinary home and small-office networks (WPA2-Personal or WPA3-Personal), that profile includes the shared password, sometimes called the *network security key*, so Windows can show it to you.

There are a few cases where you won't find a password:

- **Enterprise networks** at work, school or university usually sign you in with your own username and password rather than one shared key, so there is nothing to display.
- **Networks you've forgotten** in Windows are gone, along with their passwords.
- **Managed PCs** may have the option restricted by your organisation.

If you need the password for a brand-new device and no PC remembers it, look at the label on your router – many routers print the original network name and password there – or log in to the router's admin page.

## Method 1: See the password for the network you're connected to

This is the quickest option and doesn't need administrator rights. Microsoft's own instructions are:

1. Open **Settings** (press **Windows + I**).
2. Select **Network & internet**.
3. Select **Properties** for your Wi-Fi connection (shown at the top of the page).
4. Next to **Wi-Fi network password**, select **Show**.

The password appears in plain text. Check it character by character – passwords are case-sensitive, and characters such as `0` and `O`, or `l` and `1`, are easily confused.

If you don't see a **Show** button, make sure Windows is fully updated (**Settings › Windows Update › Check for updates**), because the layout of this page has changed between Windows 11 releases. If it still isn't there, use Method 3 below.

## Method 2: Find the password for a saved network you're not connected to

Windows keeps passwords for networks you've used in the past, such as a relative's home, an office you visit, or your old router. To view one:

1. Open **Settings › Network & internet › Wi-Fi**.
2. Select **Manage known networks**.
3. Select the network you want.
4. Next to **Wi-Fi network password**, select **Show**.

This is also a good moment to tidy up. Each network in this list has a **Forget** button; removing networks you no longer use reduces clutter and stops Windows trying to join them automatically. Just make sure you've noted any password you still need first, because forgetting a network deletes its saved password. Forgetting and rejoining is also a standard fix when a connection misbehaves – see our guide to [Wi-Fi that's connected but has no internet](/articles/wifi-connected-no-internet/).

## Method 3: Use netsh to list and export saved Wi-Fi profiles

The `netsh wlan` commands built into Windows can list every saved Wi-Fi profile and export them. This method is useful when the Settings option is missing, when you want to check several networks at once, or when you're helping someone over the phone.

### Step 1: List the saved networks

Open **Terminal** or **Command Prompt** (search for "cmd" in the Start menu) and run:

```
netsh wlan show profiles
```

Under **User profiles**, you'll see the name of every Wi-Fi network your PC has saved. Note the exact name of the one you need, including capital letters and spaces.

### Step 2: Export the profile with the password visible

> **Warning:** the next command writes the password into a file in plain, readable text. Use a folder you control, and delete the file as soon as you've finished (Step 4).

Microsoft documents that the password is included in plain text only when the command is run by a **local administrator**; otherwise it is encrypted. So open an administrator window: search for **Command Prompt** (or **Terminal**) in the Start menu, right-click it, choose **Run as administrator**, and accept the User Account Control prompt.

Create a temporary folder and export the profile into it, replacing `HomeWiFi` with your network's name:

```
mkdir C:\WiFiExport
netsh wlan export profile name="HomeWiFi" folder="C:\WiFiExport" key=clear
```

The folder must already exist, which is why we create it first. Windows saves one XML file per profile, named after the wireless interface and the profile – for example, *Wi-Fi-HomeWiFi.xml*.

If you leave out `name="..."`, netsh exports every saved profile, which is handy when you're moving to a new laptop and want a record of all your networks.

### Step 3: Read the password from the file

Open the XML file in **Notepad** (right-click › **Open with** › **Notepad**). Look for the section called `sharedKey`. Inside it:

- `<keyMaterial>` holds the network key or passphrase – this is the password.
- `<protected>false</protected>` means the key is unencrypted and readable.

If `protected` says **true** and the key material is a long string of hexadecimal characters, the password was encrypted – usually because the command wasn't run from an administrator terminal. Re-run Step 2 as an administrator.

### Step 4: Delete the exported file

Once you have the password, remove the folder and everything in it:

```
rmdir /s /q C:\WiFiExport
```

Double-check the folder name before pressing Enter, because `/s /q` deletes the folder and its contents without asking for confirmation. For more on what `netsh` and other built-in tools can do, see our [network troubleshooting commands guide](/articles/network-troubleshooting-commands/).

## Optional: remove a saved network from the command line

If you'd rather tidy up from the terminal than through Settings, netsh can delete a saved profile:

```
netsh wlan delete profile name="OldNetwork"
```

This removes the profile, and its saved password, from all wireless adapters. Only do this for networks you no longer need.

## Keeping your Wi-Fi password safe

Finding the password is often the moment people realise it's weak or has been shared too widely. A few sensible habits:

- **Don't send the password by email or post it in group chats.** Tell people in person, or use your phone's built-in Wi-Fi sharing feature where available.
- **Use a guest network** for visitors if your router supports it, so they don't share the network your own computers use.
- **Change the password** from your router's admin page if it's still the default, if it's short, or if you've given it to people you no longer want on your network. Every device will then need the new password.
- **Store it in a password manager** so you never have to dig for it again – our guide to [strong passwords and password managers](/articles/strong-passwords-password-manager/) explains how.

If you change the password and a Windows PC then refuses to reconnect or keeps dropping off, forget the old network and join it again with the new password. Our guide to [fixing Wi-Fi that keeps disconnecting in Windows 11](/articles/wifi-keeps-disconnecting-windows-11/) covers other causes.

## Conclusion

For most people, finding a saved Wi-Fi password in Windows 11 takes seconds: **Settings › Network & internet › Properties › Show** for the current network, or **Manage known networks** for one you've used before. When that option isn't available, `netsh wlan show profiles` lists every saved network, and an export with `key=clear` from an administrator terminal reveals the password – just remember to delete the exported file afterwards. And if no device remembers the password at all, the router's label or admin page is your next stop.
