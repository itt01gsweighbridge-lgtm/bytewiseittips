---
title: "Wi-Fi Option Missing in Windows 11? How to Get It Back Safely"
description: "No Wi-Fi button in Windows 11 quick settings or Settings? Check the switch, adapter and WLAN AutoConfig service, then reinstall the driver step by step."
date: 2026-12-30
category: networking
keywords: [wifi option missing windows 11, no wifi button, wifi adapter missing, wlan autoconfig, netsh wlan show drivers, wifi driver, network reset]
relatedSlugs: [wifi-keeps-disconnecting-windows-11, wifi-connected-no-internet, network-troubleshooting-commands]
faq:
  - q: "Why did the Wi-Fi option disappear from Windows 11?"
    a: "Usually because Windows can no longer use the wireless adapter. The most common causes are a physical Wi-Fi switch turned off, the adapter disabled in Device Manager, the WLAN AutoConfig service not running, or a missing or corrupted driver – often after an update."
  - q: "Can I get online while the Wi-Fi option is missing?"
    a: "Yes, if your PC has an Ethernet port you can plug it straight into the router with a network cable. A wired connection lets Windows Update and the manufacturer's website download the driver you need."
  - q: "Will reinstalling the Wi-Fi driver or resetting the network delete my files?"
    a: "No. Both only affect network drivers and settings. You will need to re-enter saved Wi-Fi passwords after a network reset, and you may need to reinstall VPN software, but your documents and apps are untouched."
references:
  - title: "Microsoft Support – Fix Wi-Fi connection issues in Windows"
    url: "https://support.microsoft.com/en-us/windows/experience/connectivity-networking/fix-wi-fi-connection-issues-in-windows"
  - title: "Microsoft Learn – Wireless network connectivity issues troubleshooting"
    url: "https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/wireless-network-connectivity-issues-troubleshooting"
  - title: "Microsoft Learn – netsh wlan command reference"
    url: "https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-wlan"
  - title: "Microsoft Learn – Wireless LAN overview (WLAN AutoConfig service)"
    url: "https://learn.microsoft.com/en-us/windows-server/networking/technologies/wlan/wireless-networking"
---

You open the network menu on the taskbar to join a Wi-Fi network – and the Wi-Fi button simply isn't there. There's no list of networks, and the Wi-Fi entry may be missing from **Settings › Network & internet** too. It's an alarming sight, but it rarely means the hardware has failed.

When the Wi-Fi option vanishes, Windows is telling you it can't currently use a wireless adapter. Microsoft's troubleshooting documentation narrows this down to a short list of causes: the adapter is switched off or disabled, the service that manages wireless connections isn't running, or the driver is missing or damaged. This guide checks each one in turn, starting with steps that change nothing and ending with the more disruptive fixes.

If you *can* see the Wi-Fi option but the connection keeps dropping, see [Wi-Fi keeps disconnecting in Windows 11](/articles/wifi-keeps-disconnecting-windows-11/) instead.

> **Tip:** if your PC has an Ethernet port, connect it to the router with a cable while you work through this guide. Having internet access makes it much easier to download drivers and updates.

## Step 1: Restart the PC properly

Start with a full restart, not a shutdown. Select **Start › Power › Restart**. A restart reloads drivers and services from scratch and often brings a temporarily stuck adapter back. If you only ever close the lid or shut down, Windows may be resuming a saved state rather than starting fresh.

## Step 2: Check airplane mode and the physical Wi-Fi switch

Airplane mode turns off all wireless radios. Go to **Settings › Network & internet › Airplane mode** and make sure it's turned **off**.

Next, look at the laptop itself. Microsoft notes that some laptops have a **physical Wi-Fi switch**, and if it's turned off Windows can't use the adapter. It may be a small slider on the side or front edge. Many laptops instead use a key on the keyboard marked with a wireless or aeroplane symbol, sometimes pressed together with the **Fn** key – your manufacturer's manual will confirm which. Make sure wireless is switched on, then check the taskbar network menu again.

## Step 3: Run the network troubleshooter

Windows 11 includes an automated **Network and Internet troubleshooter** in the **Get Help** app. Search for **Get Help** in the Start menu, open it and search for the network troubleshooter, then follow the prompts. It can detect and fix some common problems, including a disabled adapter, without you changing anything by hand.

## Step 4: Check the adapter in Device Manager

Device Manager shows whether Windows can see your wireless hardware at all.

1. Right-click the **Start** button and choose **Device Manager**.
2. Expand **Network adapters**.
3. Look for an entry containing “Wireless”, “Wi-Fi”, “WLAN” or “802.11”.

What you find tells you where to go next:

- **The adapter has a small downward arrow on its icon.** It's disabled. Right-click it and choose **Enable device** – Microsoft lists this as one of the first fixes when the Wi-Fi option is missing.
- **The adapter has a yellow warning triangle.** Windows can see it but the driver has a problem. Double-click it and note the message under **Device status**, then continue to Step 6.
- **There's no wireless adapter listed.** The driver may be missing entirely. Skip to Step 6, where you'll install it from the manufacturer.

## Step 5: Make sure the WLAN AutoConfig service is running

Windows uses a background service called **WLAN AutoConfig** (internal name *WlanSvc*) to scan for wireless networks and manage your Wi-Fi connections. Microsoft's troubleshooting guidance points out that **if WlanSvc is stopped, the Wi-Fi control is hidden** – which looks exactly like a missing Wi-Fi option, even though the hardware is fine.

1. Press **Windows key + R**, type `services.msc` and press **Enter**.
2. Scroll down to **WLAN AutoConfig**.
3. If its status is blank (stopped), right-click it and choose **Start**. If it's already running, right-click it and choose **Restart**.
4. Double-click the service and check that **Startup type** is set to **Automatic**, so the problem doesn't return after the next restart.

You can also check from the command line. Open **Command Prompt as administrator** (search for **cmd**, right-click it and choose **Run as administrator**) and run:

```
netsh wlan show drivers
netsh wlan show interfaces
```

According to Microsoft's netsh reference, the first command lists details of installed wireless LAN drivers and the second lists the wireless interfaces Windows has detected. If they report that the wireless service isn't running, start it with:

```
net start wlansvc
```

If the commands show no wireless interface at all, the problem is the driver or the hardware rather than the service. Our guide to [network troubleshooting commands](/articles/network-troubleshooting-commands/) explains other useful diagnostic commands.

## Step 6: Update or reinstall the Wi-Fi driver

A damaged or missing driver is the most common reason for a Wi-Fi adapter disappearing, particularly after a major Windows update.

First, try the gentle option. Go to **Settings › Windows Update**, select **Check for updates**, install everything offered (including optional driver updates) and restart. This works best if you have a wired connection from the tip above.

If that doesn't help, reinstall the driver.

> **Before you start:** on another device, go to your laptop or motherboard manufacturer's support website, enter your exact model and download the latest **wireless (WLAN) driver**. Copy it to the PC on a USB stick. Microsoft recommends having this saved first, because after uninstalling you may have no internet access until a driver is installed.

1. In **Device Manager**, expand **Network adapters**.
2. Right-click your Wi-Fi adapter and choose **Uninstall device**.
3. Tick **Attempt to remove the driver for this device**, then select **Uninstall**.
4. Select **Start › Power › Restart**.

Windows normally detects the adapter after the restart and reinstalls a driver automatically. If the Wi-Fi option still doesn't appear – or if the adapter wasn't listed in Device Manager in the first place – run the driver installer you downloaded, then restart again.

## Step 7: Reset the network as a last resort

Microsoft describes Network reset as the last step to try. It removes and reinstalls all network adapters and returns networking settings to their defaults.

> **Warning:** you'll need to re-enter saved Wi-Fi passwords. Microsoft notes you might also need to reinstall VPN clients or virtual switch software such as Hyper-V, and known networks might be set to the public profile.

1. Go to **Settings › Network & internet › Advanced network settings**.
2. Select **Network reset**, then **Reset now**, and confirm with **Yes**.
3. Let the PC restart.

## When to suspect hardware

If the adapter never appears in Device Manager even after installing the manufacturer's driver, the internal Wi-Fi card may have failed or come loose. An inexpensive USB Wi-Fi adapter is a quick way to test: if Wi-Fi works with it, the internal adapter is the likely culprit, and a repair shop or the manufacturer's warranty service can replace it. On a work computer, speak to your IT department before changing drivers or services, as these are often managed centrally.

## Conclusion

A missing Wi-Fi option looks serious, but it usually comes down to one of four things: a switch, a disabled adapter, a stopped WLAN AutoConfig service or a broken driver. Work through them in order – restart, check the switch and airplane mode, run the troubleshooter, inspect Device Manager, start the service, then reinstall the driver – and most PCs will be back online within minutes. Once you're connected again, if websites still won't load, our guide to [Wi-Fi connected but no internet](/articles/wifi-connected-no-internet/) picks up from there.
