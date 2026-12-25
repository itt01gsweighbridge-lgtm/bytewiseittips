---
title: "How to Change Default Apps in Windows 11 (Browser, PDF, Email)"
description: "Change the default browser, PDF reader or email app in Windows 11, set defaults by file or link type, and fix defaults that keep switching back."
date: 2026-12-25
category: software
keywords: [change default apps windows 11, default browser windows 11, set chrome as default browser, default pdf reader windows 11, file associations windows 11, default app keeps changing]
relatedSlugs: [install-software-safely-windows, uninstall-stubborn-programs, winget-package-manager-guide]
faq:
  - q: "Why does Windows 11 ask me to set a browser for so many different types?"
    a: "Windows stores a separate default app for each file type and link type, such as .html, .htm, HTTP and HTTPS. Changing one doesn't change the others. Selecting Set default at the top of a browser's page in Default apps is the quickest way to change the main web types together, but it's still worth checking the list underneath."
  - q: "Can I make Windows ask me which app to use every time?"
    a: "Windows doesn't offer a simple setting for this. Instead, set the default you use most often and, when you occasionally need a different app, right-click the file and use Open with to pick another program just for that file."
  - q: "Why can't I change the default apps on my work laptop?"
    a: "Your organisation may set default apps centrally with a default associations configuration file through Group Policy or device management. These settings are reapplied when you sign in, so any change you make will be undone. Ask your IT team if you need a different default."
  - q: "Does changing a default app delete or uninstall anything?"
    a: "No. Changing a default only tells Windows which installed app should open a file or link type. Both apps stay installed, and you can switch back at any time."
references:
  - title: "Microsoft Support – Change default apps in Windows"
    url: "https://support.microsoft.com/en-us/windows/apps/change-default-apps-in-windows"
  - title: "Google Chrome Help – Make Chrome your default browser"
    url: "https://support.google.com/chrome/answer/95417?hl=en&co=GENIE.Platform%3DDesktop"
  - title: "Adobe – Set Acrobat as the default PDF program"
    url: "https://helpx.adobe.com/acrobat/desktop/get-started/preferences-and-settings/set-default-acrobat.html"
  - title: "Microsoft Learn – Microsoft Edge doesn't stay set as the default browser"
    url: "https://learn.microsoft.com/en-us/troubleshoot/microsoft-edge/manageability/edge-default-browser-reverts"
---

You click a link in an email and it opens in the wrong browser. You double-click a PDF and it opens in Edge instead of Adobe Acrobat. Or you've installed a new photo viewer, but Windows keeps using the old one. All of these come down to **default apps**: the setting that tells Windows which program should open each kind of file or link.

Windows 11 gives you precise control over defaults, but the layout can be confusing at first, because Windows tracks a separate default for every file type and link type. This guide explains how the settings work, walks through the most common changes, and shows what to do when a default won't stick. None of these steps removes any software, so they're safe to try.

## How default apps work in Windows 11

Every file has a type, shown by its extension: `.pdf`, `.jpg`, `.docx`, `.html` and so on. Links have types too, called protocols, such as **HTTP** and **HTTPS** for web pages or **MAILTO** for email addresses. Windows keeps one default app for each of these.

Microsoft's troubleshooting guidance puts it plainly: Windows stores a separate default for each protocol and file type, and changing one association doesn't change the others. That's why setting a new browser for `.html` files doesn't automatically make it open web links from other apps. Keep this in mind and the rest of this guide will make sense.

You'll find all of these settings in one place:

1. Select **Start › Settings**.
2. Go to **Apps › Default apps**.

The page offers two ways to work: setting a default **for a file type or link type**, or setting defaults **for an application**. Both change the same underlying settings, so use whichever is easier for the job.

## Change your default web browser

The browser is the default people most often want to change. Google's official steps for Chrome on Windows 11 are:

1. Select **Start**, then **Settings › Apps › Default apps**.
2. Under **Set defaults for applications**, type **Chrome** in the search box.
3. Select **Google Chrome**.
4. At the top, next to **Make Google Chrome your default browser**, select **Set default**.

The same approach works for any installed browser. Search for its name, select it and use the **Set default** button at the top of its page. To switch back to Edge, select **Microsoft Edge** in the same list and choose **Set default** next to *Make Microsoft Edge your default browser*.

After selecting **Set default**, scroll down the browser's page and review the list of file and link types. Google recommends this to make sure the change has been applied to the right types. The most important ones for a browser are **.htm**, **.html**, **HTTP** and **HTTPS**. If any still shows another browser, select it and choose your preferred one.

If you haven't installed the browser yet, download it only from its official website or the Microsoft Store. Our guide to [installing software safely on Windows](/articles/install-software-safely-windows/) explains how to avoid fake download sites.

## Set the default app for a specific file type

When only one type of file is opening in the wrong program, it's quicker to change that type directly:

1. Go to **Settings › Apps › Default apps**.
2. In the search box under **Set a default for a file type or link type**, type the extension, including the dot, for example `.pdf`, `.jpg` or `.txt`.
3. Select the result shown under the search box.
4. Choose the app you want from the list and confirm.

This also works for link types. For example, typing **MAILTO** lets you choose which app opens when you click an email address on a web page, which is handy if you use Outlook, Thunderbird or another desktop email program.

## Change the default from a file's Properties

You can also change the default straight from a file in File Explorer. Adobe documents this method for making Acrobat the default PDF program, and it works for other file types too:

1. Right-click a file of the type you want to change, for example a PDF, and select **Properties**.
2. In the Properties window, select **Change** next to *Opens with*.
3. Select the app you want from the list, then select **Set default**.
4. Select **OK** to close the Properties window.

Adobe notes that if you have both Acrobat and Acrobat Reader installed, you should choose Acrobat; if only Reader is installed, choose **Acrobat Reader**. Adobe also points out that if your settings are managed by an administrator, the **Change** button may be unavailable. That usually means your organisation controls defaults (see below).

## Set all the defaults for one app

If you've installed a new app and want it to handle everything it can, use the per-app view:

1. Go to **Settings › Apps › Default apps**.
2. Under **Set defaults for applications**, search for and select the app.
3. Windows lists each file and link type the app can open, with the current default beneath each one.
4. Select any type and choose the new app to change it.

This is useful for media players, image viewers and email apps, which can handle dozens of types. If an app doesn't appear in the list at all, it may not have installed correctly. Reinstalling it, for example with [winget](/articles/winget-package-manager-guide/), often fixes that.

## If a default keeps switching back

Sometimes a change works for a while and then quietly reverts. Microsoft lists several reasons this can happen:

- **Another app asks to be the default and you accept.** Browsers in particular often show a "make me your default" prompt. Check the other app's settings and turn off that prompt if it has one.
- **A Windows update or profile reset changes associations.** Windows shows a notification saying an app default was reset. Go back to **Default apps** and set it again.
- **Only some types were changed.** Because each type is separate, a browser might own HTTPS links but not `.html` files. Review every type in the app's list, as described above.
- **Your organisation manages the device.** A default associations configuration file deployed through Group Policy or device management resets the associations each time you sign in.

After fixing any of these, Microsoft suggests signing out and back in to check that the change stays.

## Work and school devices

On a managed PC, default apps are often controlled by IT, and changes you make will be undone at your next sign-in. Don't try to work around this; ask your IT team instead.

If you're the administrator, Microsoft's guidance is to check for a policy called **Set a default associations configuration file**. You can see which policies apply to a PC by creating a Group Policy report:

```
gpresult /h "%TEMP%\gpresult.html"
```

To see which defaults are currently in effect, export them to a file from an elevated Command Prompt (search for **cmd**, right-click it and choose **Run as administrator**):

```
Dism /Online /Export-DefaultAppAssociations:"%TEMP%\DefaultAssoc.xml"
```

Open the XML file in Notepad and look at the entries for `.html`, `.htm`, `http` and `https` to confirm which browser is set. Microsoft also notes that Windows doesn't apply an association for an app that isn't installed, so make sure the app is installed before the configuration file is processed.

## Conclusion

Changing default apps in Windows 11 is simple once you know that every file and link type has its own setting. For a browser, use **Set default** on its page in **Settings › Apps › Default apps** and then check the HTTP, HTTPS, .htm and .html entries. For a single file type, search for its extension or use the file's **Properties › Change** button. If a default keeps reverting, look for a competing app's prompt, a recent update or, on work devices, a policy set by IT. And if an old app keeps taking over and you no longer need it, our guide to [removing stubborn programs](/articles/uninstall-stubborn-programs/) can help you uninstall it cleanly.
