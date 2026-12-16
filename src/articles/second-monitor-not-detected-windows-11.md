---
title: "Second Monitor Not Detected in Windows 11? How to Fix It"
description: "External monitor not detected or showing 'no signal' in Windows 11? Check the input, cable, USB-C port, dock and graphics driver with these safe, ordered steps."
date: 2026-12-16
category: hardware
keywords: [second monitor not detected, external monitor, no signal, hdmi, usb-c display, displayport alt mode, graphics driver, windows 11]
relatedSlugs: [computer-wont-turn-on, usb-c-cables-chargers-buying-guide, check-pc-specs-windows-11]
faq:
  - q: "Why does my monitor say 'no signal' when it is plugged in?"
    a: "The monitor has power but isn't receiving a picture. Common reasons are the wrong input being selected in the monitor's menu, a loose or faulty cable, or a cable plugged into a port that isn't sending video. On a desktop PC with a separate graphics card, make sure the cable goes to the graphics card rather than the motherboard."
  - q: "Can I run two monitors from one HDMI port with a splitter?"
    a: "Not as two separate screens. Microsoft explains that a display splitter duplicates the same signal instead of creating two independent ones. To extend your desktop you need another video output, a suitable docking station or a USB display adapter that your PC supports."
  - q: "Do all USB-C ports work with a monitor?"
    a: "No. The port has to support video, normally through DisplayPort Alt Mode or Thunderbolt. A USB-C port that only handles data or charging won't show a picture. Look for a DisplayPort or Thunderbolt symbol beside the port, or check the laptop's manual."
references:
  - title: "Microsoft Support – Troubleshoot external monitor connections in Windows"
    url: "https://support.microsoft.com/en-us/windows/hardware/display-graphics/troubleshoot-external-monitor-connections-in-windows"
  - title: "Microsoft Support – How to use multiple monitors in Windows"
    url: "https://support.microsoft.com/en-us/windows/hardware/display-graphics/how-to-use-multiple-monitors-in-windows"
  - title: "Dell Support – How to Fix Multiple Monitors Not Being Detected"
    url: "https://www.dell.com/support/kbdoc/en-us/000132851/how-to-troubleshoot-multiple-monitor-issues"
  - title: "DisplayPort.org – Frequently asked questions (USB-C and DisplayPort Alt Mode)"
    url: "https://www.displayport.org/faq/"
---

You connect a second screen to your laptop or PC and nothing happens: the monitor says **“No signal”**, or Windows carries on as if it isn’t there. The fault is often something simple, such as the wrong input, a tired cable or a USB-C port that was never able to send video.

Work through these steps in order. The early ones change nothing on your PC; the driver steps come later, once you have ruled out the easy causes.

## Step 1: Check the display mode and ask Windows to look again

Windows may already see the monitor but be set not to use it.

1. Press <kbd>Win</kbd>+<kbd>P</kbd>.
2. Choose **Extend** to spread your desktop across both screens, or **Duplicate** to show the same picture on each. If **PC screen only** was selected, that explains the blank monitor.

If nothing appears, make Windows search for the display:

1. Open **Settings › System › Display**.
2. Expand **Multiple displays**.
3. Select **Detect**.

If the screen does show up but the mouse moves off the wrong edge, select **Identify** to see which number belongs to which screen. Drag the numbered boxes to match your desk, then select **Apply**.

## Step 2: Check the monitor’s power and input

Look at the monitor’s power light. The colours vary by brand, but on Dell monitors, for example, [Dell explains](https://www.dell.com/support/kbdoc/en-us/000132110/how-to-troubleshoot-a-dell-desktop-monitor) that solid white or green means the monitor is receiving a signal. Amber, orange or blinking white means it has power but no video signal, and no light means no power.

Then check two things:

- **The input source.** Use the monitor’s own buttons to open its menu and find **Input** or **Source**. Pick the port your cable is plugged into *at the monitor end*, such as HDMI 1 or DisplayPort.
- **A power reset.** Microsoft’s advice for Surface devices is to unplug the external display from its power outlet and plug it back in. It is worth trying with any monitor.

## Step 3: Test the cable, the port and the monitor separately

The aim here is to find out which part is at fault by changing one thing at a time.

1. **Reseat the cable** firmly at both ends.
2. **Disconnect everything else.** Microsoft warns that docks, dongles, adapters and other hardware can cause conflicts. If you can, connect the monitor straight to the PC.
3. **Try a different cable.** If the new one works, the old one was faulty.
4. **Try a different video port** on the PC, if it has one.
5. **Try the monitor with another computer**, or connect your PC to a TV.

The result tells you where to look next:

| What happens | Likely cause |
|---|---|
| Monitor fails with every computer and cable | The monitor itself |
| Monitor works with another computer | Your PC’s port, settings or driver |
| Works directly but not through a dock or adapter | The dock or adapter |
| Works with a different cable | The original cable |

### Using a desktop PC?

If your desktop has a separate graphics card, plug the monitor into the **graphics card’s** ports, which are usually lower down on the back panel. Dell describes using the motherboard’s port instead as a common cause of a “no signal” screen. If there is no picture on *any* screen, follow our guide to a [computer that won’t turn on or shows no display](/articles/computer-wont-turn-on/).

## Step 4: Using USB-C? Make sure the port supports video

USB-C describes the shape of the connector, not everything it can do. To send a picture, the laptop’s port normally needs **DisplayPort Alt Mode** (a way of carrying a video signal over USB-C) or **Thunderbolt**. If the port only supports data or charging, the screen stays blank. Plugging a monitor into the wrong type of port doesn’t damage anything, according to the DisplayPort FAQ; there is simply no image.

Check the following:

- **The symbol by the port.** A DisplayPort or Thunderbolt logo is a good sign. Not every maker labels its ports, so check the specifications or manual for your exact model if yours is unmarked. Our guide to [checking your PC specs in Windows 11](/articles/check-pc-specs-windows-11/) shows how to find the model name.
- **The cable.** A cable sold mainly for charging may not carry video. Use the one supplied with the monitor or a full-featured USB-C cable. Our [USB-C cable and charger guide](/articles/usb-c-cables-chargers-buying-guide/) explains the labels.
- **The adapter or hub.** Remove the adapter and push it back in firmly, then test it on another screen. The DisplayPort FAQ also points out that an ordinary USB hub doesn’t pass on DisplayPort Alt Mode, so a basic hub is no substitute for a dock designed for displays.

If your laptop has no video-capable USB-C port, use its HDMI port, or ask the manufacturer which docks or USB display adapters work with your model.

## Step 5: Reset the graphics driver and restart

If a monitor that used to work has suddenly stopped, save your work and press:

<kbd>Win</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>

This restarts the graphics driver. A short beep and a brief flash are normal. If that doesn’t help, select **Start › Power › Restart**. Still nothing? Choose **Shut down** instead, then switch the PC back on with the monitor connected.

## Step 6: Install updates

Go to **Settings › Windows Update**, select **Check for updates**, install what is offered and restart.

Next, visit your PC maker’s support page for your exact model and look for newer graphics and chipset drivers and BIOS updates. Dell lists outdated versions of these as a common cause of display detection problems.

> **Before a BIOS update:** plug a laptop into the mains, close your apps and follow the manufacturer’s instructions exactly. Don’t switch the PC off part-way through, because an interrupted update can stop it from starting.

## Step 7: Roll back or reinstall the graphics driver

If the problem began just after an update, going back to the previous driver may fix it. You need administrator rights, so on a work computer ask your IT team first.

### Roll back the driver

1. Search for **Device Manager** on the taskbar and open it.
2. Expand **Display adapters**.
3. Right-click your graphics adapter and select **Properties**.
4. Open the **Driver** tab and select **Roll Back Driver**.
5. Restart the PC.

If the button is greyed out, reinstall the driver instead.

### Reinstall the driver

> **Before you start:** save your work, and download the correct graphics driver from your PC or graphics card maker so that you have it ready. The screen may flicker, go blank briefly or use a low resolution until the driver is back. Write these steps down first, because you may be asked to restart.

1. In **Device Manager**, expand **Display adapters**.
2. Right-click the adapter and select **Uninstall device**.
3. Tick **Attempt to remove the driver for this device**, then select **Uninstall**.
4. Restart the PC.
5. Open **Device Manager** again, right-click the adapter and select **Update driver**.
6. Choose the option to search automatically and follow the prompts, or run the driver you downloaded.

## Adding a third screen? Check the limits

If one external monitor works but the next doesn’t, you may have reached a limit rather than found a fault:

- **The graphics hardware may not support that many screens.** Check the specifications for your PC or graphics adapter.
- **A splitter won’t help.** It copies one signal to two screens instead of creating a second independent display.
- **Connection order or resolution may matter.** Dell suggests disconnecting all the monitors, reconnecting them one at a time and trying a lower resolution on each.

## When to get help

Contact the manufacturer or a repair shop if the monitor fails with several computers and cables, if a port is loose or visibly damaged, or if no external screen works on your PC after the driver steps. Check the warranty first. If the trouble started very recently, Dell also suggests trying **System Restore** before considering a full reset of the PC.

## Conclusion

When Windows 11 doesn’t detect a second monitor, start with the quick checks: press <kbd>Win</kbd>+<kbd>P</kbd>, select **Detect** and confirm the monitor’s input. Then swap the cable, port and screen one at a time to find the weak link, and make sure any USB-C port you use can send video. Leave driver changes until last.
