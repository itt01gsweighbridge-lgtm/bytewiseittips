---
title: "USB-C Cables and Chargers Explained: How to Buy the Right One"
description: "Not all USB-C cables and chargers are equal. Learn what watts, USB Power Delivery, PPS and cable logos mean so you buy the right charger for a phone or laptop."
date: 2026-12-02
category: buying-guides
keywords: [usb-c cable, usb-c charger, usb power delivery, pps charger, 240w cable, laptop charger, buying guide]
relatedSlugs: [laptop-plugged-in-not-charging, android-phone-not-charging, android-battery-draining-fast]
faq:
  - q: "Can I charge my phone with my laptop's USB-C charger?"
    a: "Usually, yes. USB Power Delivery chargers agree a safe power level with the device before supplying more than the basic amount, so a higher-wattage laptop charger will normally charge a phone at the phone's own maximum. Check your phone maker's guidance, and use a charger that meets the safety standards for your country."
  - q: "Is it safe to use a lower-wattage charger with my laptop?"
    a: "Apple says a USB-C Mac can be charged with any USB-C power adapter, even one with lower wattage than recommended, but it will charge more slowly – and if the laptop is working hard, the battery may still drain. Windows laptops vary: some refuse to charge from low-power chargers and show a 'Slow charger' or 'PC isn't charging' message. Check your laptop's specifications for its minimum."
  - q: "Why does my phone charge slowly even with a fast charger?"
    a: "The cable, the charging standard and the power source all matter. A USB-A to USB-C cable, a charger that doesn't support the fast-charging standard your phone uses (such as PPS for many Android phones), or charging from a laptop's USB port can all slow things down. A damaged cable is another common cause."
references:
  - title: "Microsoft Support – Fix USB-C problems in Windows"
    url: "https://support.microsoft.com/en-us/windows/hardware/usb/fix-usb-c-problems-in-windows"
  - title: "Apple Support – Use a power adapter with your Mac"
    url: "https://support.apple.com/en-us/109509"
  - title: "Google Pixel Phone Help – Charge your Pixel phone"
    url: "https://support.google.com/pixelphone/answer/7106961?hl=en"
  - title: "USB-IF – Cables and Connectors"
    url: "https://www.usb.org/cable_connector"
---

USB-C was meant to end the drawer full of different chargers, and in many ways it has: the same oval connector now charges phones, tablets, laptops, headphones and handheld consoles. The catch is that the connector only tells you the *shape*. Two USB-C cables that look identical can differ hugely in how much power they carry and how fast they move data, and two USB-C chargers can behave very differently with the same laptop.

This guide explains the specifications that actually matter so you can buy a charger and cable that suit your devices. It is based on published standards and manufacturer documentation, not on tests of individual products, and it doesn't recommend specific brands.

## Step 1: Find out what your device needs

Before buying anything, check what your device expects. The best sources are, in order:

1. **The charger that came with it.** The label on the plug lists its output in watts (W), or as volts (V) and amps (A) – multiply them to get watts (for example, 20V × 3.25A = 65W).
2. **The manufacturer's specifications page or manual,** which usually names the recommended charger wattage and the charging standard.
3. **Your laptop's support pages.** Apple, for example, publishes a table of the recommended adapter for each Mac model.

On a Mac you can see what a connected charger is supplying: hold the **Option** key, choose **Apple menu > System Information**, select **Power** and look under **AC Charger Information**. On Windows, the laptop maker's own utility often shows similar information. If you're not sure which model you have, our guide to [checking your PC specs in Windows 11](/articles/check-pc-specs-windows-11/) shows how to find it.

## Step 2: Understand watts and USB Power Delivery

**Watts are the headline number.** Requirements vary widely: Google lists 15W as the minimum for USB PD adapters with Pixel phones, while Apple's recommended Mac adapters range from 20W for the MacBook Neo to 140W for the 16-inch MacBook Pro. Always check your own device rather than guessing.

**USB Power Delivery (USB PD)** is the standard that lets a USB-C charger and a device negotiate a higher voltage and current than basic USB provides. The charger only supplies higher power once the device asks for it, which is why one good USB PD charger can safely charge both a phone and a laptop. The latest versions of USB PD allow up to 240W over a USB-C cable.

Key points when choosing a charger:

- **Look for "USB PD" or "Power Delivery" on the box.** Apple says any USB-C Mac can charge from any USB-C power adapter or display that supports USB PD.
- **Match or exceed the wattage your device came with.** A lower-wattage charger usually still works but charges more slowly. Microsoft notes that if a PC needs 12V and 3A for its fastest charging, a 5V, 3A charger won't provide it, and Windows may show a **Slow charger** or **PC isn't charging** notification.
- **A higher-wattage charger is fine.** The device only draws what it needs. Apple explicitly says USB-C Macs can use adapters with higher or lower wattage than recommended.

## Step 3: Check for PPS if you have an Android phone

Many Android phones use a feature of USB PD called **Programmable Power Supply (PPS)**, which lets the phone fine-tune the voltage while it charges. Google, for instance, lists "any Programmable Power Supply (PPS) power adapter rated for 30W or more" as suitable for fast charging Pixel phones, and other USB PD adapters rated 15W or more as compatible.

If your phone's fastest charging mode relies on PPS, a charger without it will still charge the phone, just not at full speed. Check the charger's specifications for "PPS" and the voltage range it supports, and check your phone maker's support page for the standard it uses. Some manufacturers also have their own proprietary fast-charging systems that only reach full speed with their own chargers.

## Step 4: Choose the right cable

This is where most confusion happens. The USB Implementers Forum (USB-IF), which manages the USB standards, states plainly that "all cables do not have the same capabilities."

### Power rating: 60W or 240W

Certified USB-C to USB-C cables must be labelled with a power rating of either **60W** or **240W**. A 60W cable is enough for phones, tablets and many laptops. Choose a **240W** cable if your laptop charges above 60W – for example with a 96W or 140W adapter – otherwise the cable can limit charging speed.

### Data speed

Cables also differ in data speed, from basic USB 2.0 (480Mbps) to 5Gbps, 10Gbps, 20Gbps, 40Gbps and 80Gbps. Certified cables faster than USB 2.0 carry a combined logo showing both speed and power, such as "40Gbps / 240W".

- **For charging only,** a USB 2.0 charging cable with the right power rating is fine.
- **For external SSDs, docks and monitors,** you need a faster cable. Microsoft's USB-C troubleshooting guide notes that USB4, Thunderbolt and display features can be limited if the cable doesn't support them, and recommends using the cable from the device or dock maker, or a certified cable. If a screen stays blank over USB-C, see our guide to fixing a [second monitor that isn't detected](/articles/second-monitor-not-detected-windows-11/).

### Charge-only and data-only cables

Some cables do one job well and the other badly. Apple warns that some USB-C cables only support data transfer and won't charge a Mac. Equally, cheap charging cables often transfer data at USB 2.0 speed only. If a cable came with headphones or a small gadget, don't assume it will charge a laptop quickly.

> **Tip:** Label your good cables, or buy them in a distinctive colour, so a 240W/40Gbps cable doesn't get mixed up with a basic one.

## Step 5: Buy safely

Chargers handle mains electricity, so this is not the place to save a few pounds on an unknown brand.

- **Buy from reputable retailers and brands.** Apple says third-party adapters should comply with applicable international and regional safety standards; look for the safety markings required where you live and a proper manufacturer's name and address.
- **Look for USB-IF certification logos** on packaging or the cable itself. USB-IF says only products that have passed its compliance testing may display them.
- **Be wary of very cheap chargers claiming huge wattages** with no detailed specifications.
- **Stop using damaged cables and chargers.** Frayed cables, bent connectors, scorch marks or a charger that gets unusually hot are signs to replace it. Apple advises that if a Mac only charges when a cable is held at a certain angle, you should stop using that cable.

## Step 6: Consider multi-port chargers carefully

Multi-port chargers are convenient for travel, but their headline wattage is usually the *total*, shared between ports. A "100W" two-port charger might give 100W to one device but much less to each when two are connected. Check the manufacturer's table showing how power is split, and make sure the port you'll use for your laptop can supply its required wattage on its own.

Also remember that charging from a laptop's USB-C port, a hub or a dock is usually slower than a wall charger. Google recommends a wall outlet rather than a laptop USB-C port for faster Pixel charging, and Microsoft lists connecting the charger through a hub or dock as a cause of slow charging.

## If it still won't charge properly

If you've bought a suitable charger and cable and your device still charges slowly or not at all, the problem may be the port, the battery or the device's settings rather than the accessories. Our guides to fixing a [laptop that's plugged in but not charging](/articles/laptop-plugged-in-not-charging/) and an [Android phone that won't charge](/articles/android-phone-not-charging/) walk through the next steps, from cleaning the port to checking battery health.

## Conclusion

To buy the right USB-C gear, start with what your device needs: its wattage and charging standard. Then choose a USB PD charger that meets or exceeds that wattage (with PPS for many Android phones), and a cable whose power rating – 60W or 240W – and data speed match the job. Buy certified products from reputable sellers, replace anything damaged, and one good charger and cable can genuinely cover most of your devices.
