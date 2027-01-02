---
title: "Laptop Touchpad Not Working in Windows 11? How to Fix It"
description: "Laptop touchpad stopped working in Windows 11? Check the touchpad switch, settings, external mouse, drivers and battery with these safe, ordered steps."
date: 2027-01-02
category: hardware
keywords: [touchpad not working, laptop touchpad, windows 11 touchpad, trackpad, touchpad driver, device manager, touchpad settings]
relatedSlugs: [second-monitor-not-detected-windows-11, laptop-plugged-in-not-charging, laptop-overheating-fixes]
faq:
  - q: "Why did my touchpad stop working after I plugged in a mouse?"
    a: "Windows 11 can turn the touchpad off automatically while a mouse is connected. In Settings › Bluetooth & devices › Touchpad, expand the section next to the Touchpad switch and make sure 'Leave touchpad on when a mouse is connected' is ticked."
  - q: "How do I use my laptop if both the touchpad and mouse are not working?"
    a: "You can get around with the keyboard. Press the Windows key, type what you want to open and press Enter. Use Tab and the arrow keys to move between items, Spacebar to flip a switch, and Shift+F10 to open a right-click menu."
  - q: "Is a touchpad that feels raised or won't click a hardware fault?"
    a: "It can be a sign of a swollen battery pushing up from underneath. Dell lists a touchpad that looks distorted or doesn't click properly as a warning sign. Stop using the laptop, unplug it and have the battery checked by a professional."
references:
  - title: "Microsoft Support – Fix touchpad problems in Windows"
    url: "https://support.microsoft.com/en-us/windows/hardware/input-devices/fix-touchpad-problems-in-windows"
  - title: "Microsoft Support – Touch gestures for Windows"
    url: "https://support.microsoft.com/en-us/windows/hardware/input-devices/touch-gestures-for-windows"
  - title: "Dell Support – Fixing Your Laptop Touchpad not Working in Windows"
    url: "https://www.dell.com/support/kbdoc/en-us/000123353/touchpad-usage-and-troubleshooting-guide"
  - title: "Dell Support – Disabling or Enabling the Touchpad on a Dell Laptop"
    url: "https://www.dell.com/support/kbdoc/en-us/000124374/disabling-or-enabling-the-touchpad-on-a-dell-notebook"
---

When a laptop touchpad suddenly stops responding, the pointer freezes, vanishes or jumps about, and everyday tasks become a struggle. The good news is that most cases have a simple cause: the touchpad has been switched off, Windows is ignoring it because a mouse is plugged in, or its driver needs refreshing. Genuine hardware faults are less common, but one of them – a swelling battery – needs attention straight away.

Work through the steps below in order. The first ones change nothing on your laptop; the driver steps come later.

## Before you start: getting around without a touchpad

If you have a spare USB or Bluetooth mouse, plug it in now – it makes every step easier. If you don't, you can still use the keyboard:

- Press the <kbd>Windows</kbd> key, type the name of what you want (for example **touchpad settings**) and press <kbd>Enter</kbd>.
- Press <kbd>Tab</kbd> and the arrow keys to move between items, and <kbd>Spacebar</kbd> to turn a switch on or off.
- Press <kbd>Shift</kbd>+<kbd>F10</kbd> to open a right-click menu. On some laptops it is <kbd>Shift</kbd>+<kbd>Fn</kbd>+<kbd>F10</kbd>.

> **Safety check first:** if the touchpad looks raised or distorted, doesn't click properly, the case has gaps or the laptop rocks on a flat desk, the battery underneath may be swelling. Dell lists these as warning signs. Stop using the laptop, unplug it and have it checked by a professional. Our guide to [a laptop that is plugged in but not charging](/articles/laptop-plugged-in-not-charging/) explains more about battery warning signs.

## Step 1: Restart and keep the touchpad clean

It sounds basic, but it is worth doing properly:

1. Wipe the touchpad and dry your fingers. Dell notes that dirt, grease, liquids or food on the surface can stop it working reliably.
2. Restart the laptop from **Start › Power › Restart** (or press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Delete</kbd> and use the power icon in the corner).
3. While it starts, **don't touch the touchpad** until Windows has fully loaded – Dell specifically recommends this.

If the laptop won't shut down normally, you can hold the power button for about 15 seconds to force it off, but save any open work first if you can.

## Step 2: Check the touchpad hasn't been switched off

Many laptops have a key combination that turns the touchpad on and off, and it is easy to press by accident. Look along the top row of keys for one with a touchpad symbol (often a rectangle with a line through it), then press it – on some models together with <kbd>Fn</kbd>. Your laptop's manual or the manufacturer's support site shows the exact key for your model.

Next, check the setting in Windows 11:

1. Press <kbd>Windows</kbd>+<kbd>I</kbd> to open **Settings**.
2. Select **Bluetooth & devices › Touchpad**.
3. Make sure the **Touchpad** switch is **On**.

Using the keyboard only: press <kbd>Windows</kbd>, type **touchpad settings**, press <kbd>Enter</kbd>, then press <kbd>Tab</kbd> until the Touchpad switch is highlighted and press <kbd>Spacebar</kbd>.

## Step 3: Check the "mouse connected" option

Windows can switch the touchpad off whenever a mouse is connected – including a wireless receiver you have forgotten about. On the same **Bluetooth & devices › Touchpad** page, expand the section next to the **Touchpad** switch and tick **Leave touchpad on when a mouse is connected**.

If the pointer works but behaves strangely – jumping around, double-clicking on its own or moving very slowly – unplug every accessory except the charger, undock the laptop if it is on a docking station, and test again. Dell suggests then reconnecting devices one at a time to find the one causing the problem.

While you are on the Touchpad page, check the **Cursor speed** slider and the tap settings too. If the cursor jumps while you type, lowering the tap sensitivity usually helps. The **Three-finger gestures** and **Four-finger gestures** sections control swipes, as Microsoft's guide to touch gestures explains.

## Step 4: Install Windows and driver updates

Microsoft says the recommended way to update touchpad drivers is through **Windows Update**. Open **Settings › Windows Update**, select **Check for updates** and install anything offered. Restart when asked.

It is also worth checking your manufacturer's update app or support website. Dell recommends keeping the BIOS and chipset drivers up to date, because touchpad behaviour depends on them as well as on the touchpad driver itself. If updates seem stuck, see our guide to [fixing a stuck Windows update](/articles/windows-update-stuck-fix/).

> **Warning:** if you update the BIOS, keep the laptop plugged in and don't switch it off during the update. An interrupted BIOS update can stop a laptop starting. Only use the update from your manufacturer's official site or app.

## Step 5: Reinstall the touchpad driver in Device Manager

If updating hasn't helped, reinstalling the touchpad makes Windows set it up again from scratch. Microsoft notes that reinstalling forces the latest drivers to be downloaded from Windows Update. You need to be signed in with an administrator account.

1. Right-click **Start** (or press <kbd>Windows</kbd>+<kbd>X</kbd>) and select **Device Manager**.
2. Expand **Mice and other pointing devices**. If you can't see your touchpad there, also look under **Human Interface Devices**.
3. Select the touchpad entry – it may be named after the maker, such as *Dell Touchpad*, or appear as *HID-compliant mouse* or *HID-compliant touch pad*.
4. Right-click it (or press <kbd>Shift</kbd>+<kbd>F10</kbd>) and choose **Uninstall device**, then confirm with **Uninstall**.
5. Restart the laptop. Windows reinstalls the driver automatically as it starts.

If the touchpad entry shows a yellow warning triangle, note the error message – it helps if you need to contact the manufacturer later.

You can also open Device Manager from a command prompt or the Run box (<kbd>Windows</kbd>+<kbd>R</kbd>):

```
devmgmt.msc
```

## Step 6: Run the manufacturer's hardware test

Most laptop makers include diagnostics that can test the touchpad directly. On Dell laptops, for example, open **SupportAssist**, go to **Support › Test my hardware**, select **Get started** and run the test for the **HID-compliant touch pad**. HP, Lenovo and others have their own diagnostic tools – check the support site for your model. A failed hardware test points to a faulty touchpad, cable or other internal part.

## Step 7: Go back to when it last worked

If the touchpad stopped working straight after an update or a new piece of software, a **System Restore** point can take Windows back to an earlier state without touching your personal files. It can undo recent app, driver and update changes. Dell lists this as an option before considering a full reinstall of Windows.

> **Back up first:** before resetting or reinstalling Windows, make sure your files are backed up. Follow the [3-2-1 backup rule](/articles/3-2-1-backup-rule/) if you are not sure your backup is complete.

## When to get it repaired

Contact the manufacturer or a repair shop if:

- the hardware test fails, or the touchpad doesn't appear in Device Manager at all after a restart;
- the touchpad stopped after a drop or a spill;
- you notice any sign of a swelling battery.

Microsoft's own advice is to contact the device manufacturer if updating or reinstalling the driver doesn't help. In the meantime, an inexpensive USB mouse keeps you working.

## Conclusion

A dead touchpad is usually a setting or driver problem rather than broken hardware. Restart with your hands off the touchpad, check the function key and the **Touchpad** switch in Settings, make sure Windows isn't turning it off because of a mouse, then update and reinstall the driver. If none of that works, run the manufacturer's diagnostics – and treat a raised or distorted touchpad as a battery warning, not a software fault.
