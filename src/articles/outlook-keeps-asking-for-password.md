---
title: "Outlook Keeps Asking for Your Password? How to Stop the Prompts"
description: "Stop classic Outlook asking for your password again and again: check the password, clear saved credentials, use app passwords and rebuild your profile."
date: 2026-12-07
category: microsoft-365
keywords: [outlook keeps asking for password, outlook password prompt, credential manager, outlook app password, classic outlook, microsoft 365, modern authentication]
relatedSlugs: [outlook-safe-mode-new-profile, outlook-not-receiving-emails, email-account-hacked-what-to-do]
faq:
  - q: "Why does Outlook keep asking for my password when it's correct?"
    a: "The most common reasons are that the password was changed or has expired and Outlook is still using an old saved copy, that the saved credentials in Windows are out of date, or that the email provider needs an app password because two-step verification is turned on. Less often, a damaged Outlook profile is to blame."
  - q: "Is it safe to delete Outlook entries from Credential Manager?"
    a: "Yes. Credential Manager only stores saved sign-in details. Removing an entry doesn't delete any email; Outlook simply asks you to sign in again and saves fresh details. Make sure you know your current password before you start."
  - q: "Do I need an app password for Outlook?"
    a: "Only in some cases. Providers such as Gmail and iCloud may require an app password when you add the account to Outlook and two-step verification is on. For a Microsoft account, Microsoft says you only need one if two-step verification is on and the app or device doesn't support it."
  - q: "Could a password prompt be a phishing attempt?"
    a: "It could, especially if it appears after clicking a link in an email or looks different from the usual sign-in window. If in doubt, close it and sign in by typing the provider's web address yourself instead."
references:
  - title: "Microsoft Support – Troubleshoot Outlook email setup"
    url: "https://support.microsoft.com/en-us/outlook/getstarted/troubleshoot-outlook-email-setup"
  - title: "Microsoft Support – Credential Manager in Windows"
    url: "https://support.microsoft.com/en-us/windows/security/credential-manager-in-windows"
  - title: "Microsoft Support – How to get and use app passwords"
    url: "https://support.microsoft.com/en-us/accounts-billing/manage/how-to-get-and-use-app-passwords"
  - title: "Microsoft Learn – Outlook prompts for password when Modern Authentication is enabled"
    url: "https://learn.microsoft.com/en-us/troubleshoot/outlook/authentication/outlook-prompt-password-modern-authentication-enabled"
---

You type your password, click **OK**, and a few seconds later Outlook asks for it again. Sometimes the prompt comes back every time you open Outlook; sometimes it loops endlessly and new email stops arriving. It's frustrating, but it rarely means anything is seriously wrong. In most cases Outlook is holding on to an old or rejected password, and once the saved details are cleared up the prompts stop.

This guide focuses on **classic Outlook for Windows**, the version with a **File** tab at the top left of the ribbon. The steps are ordered from the quickest and safest to the more involved, so work through them in order and stop when the prompts go away.

> **Before you start:** be wary of any password prompt that appears after clicking a link in an email, or that looks different from the normal Outlook sign-in window. Fake sign-in pages are a common way to steal passwords. If something feels wrong, close it and read our guide to [recognising phishing emails](/articles/recognise-phishing-emails/).

## Step 1: Check the basics

Microsoft's own troubleshooting advice starts with the simple things, and they catch more people out than you might think:

- **Caps Lock** – passwords are case sensitive, so make sure Caps Lock is off.
- **Full email address** – if the prompt asks for a user name, enter your complete email address (for example *jane@example.com*), not just the part before the @.
- **A recent password change** – if Outlook worked until recently, Microsoft notes the likely cause is that you changed your password with your email provider but not in Outlook, or that the password has **expired**. Expiring passwords are especially common with work and school accounts.

A good test is to sign in to your email in a web browser, by typing the provider's address yourself. If the password doesn't work there either, the problem is the password itself: reset it with your provider, or ask your IT team if it's a work account. If it works in the browser but not in Outlook, carry on.

## Step 2: Look for a hidden sign-in window

Outlook's sign-in window sometimes opens behind other windows, so it can look as though Outlook is stuck or keeps nagging. Check the taskbar for an extra window, and look at the status bar at the bottom of Outlook for a message saying a password is needed. Complete the sign-in, including any two-step verification code, and give Outlook a few minutes to reconnect.

While you're looking at the status bar, check whether it says **Working Offline**. If it does, select the **Send/Receive** tab and click **Work Offline** to turn it off, as Microsoft describes. Then check your internet connection.

## Step 3: Clear Outlook's saved credentials in Credential Manager

Windows keeps saved sign-in details for apps and networks in **Credential Manager**. If an old password is stored there, Outlook may keep trying it and fail, which shows up as repeated prompts. Removing the out-of-date entries forces Outlook to ask once and save fresh details.

This doesn't delete any email, but make sure you know your current password first.

1. Close Outlook.
2. Select the search box on the taskbar, type **credential manager** and select **Credential Manager Control panel**.
3. Select **Windows Credentials** (and check **Web Credentials** as well).
4. Look for entries that include your email address or mention Outlook or Microsoft Office. Expand each one to see its details.
5. Select **Remove** on the entries that relate to the account with the problem, and confirm.
6. Open Outlook and sign in when prompted, ticking the option to remember the password if one is offered.

If you share the PC, take care to remove only entries for your own account.

## Step 4: Update the password stored in Outlook (IMAP and POP accounts)

For email from providers other than Microsoft – your broadband provider's email, for example – Outlook stores the password in the account settings. If you changed it on the provider's website, update it here too:

1. Go to **File › Account Settings › Account Settings**.
2. On the **Email** tab, select the account and click **Change**.
3. Enter the new password, click **Next**, then **Done**.

Microsoft 365, Exchange and Outlook.com accounts work differently: you sign in through a Microsoft sign-in window rather than typing a password into the account settings, so steps 3 and 6 are the ones that usually help.

## Step 5: Use an app password if your provider needs one

If you've turned on two-step verification (also called two-factor authentication), some providers won't accept your normal password in a desktop email app. Microsoft's setup guidance says that if your email address and password are definitely correct but the account still won't connect, you may need an **app password** – a separate, generated password just for Outlook. Gmail and iCloud are the common examples, and each provider explains how to create one in its own account security settings.

For a Microsoft account, Microsoft says you only need an app password if two-step verification is on and the app or device doesn't support it, such as very old versions of Outlook. You create one in the **Additional security** section of your Microsoft account dashboard, under **App passwords**, and enter it where you'd normally type your password.

App passwords don't weaken your security when used as intended, but keep [two-factor authentication](/articles/two-factor-authentication-guide/) switched on for the account itself.

## Step 6: Create a new Outlook profile

If the prompts continue, the Outlook profile – which stores your account settings – may be damaged. Creating a new profile is safe for Microsoft 365, Exchange and Outlook.com accounts, because your email is stored on the server and downloads again. If you use a POP account, know where your .pst data file is before you begin.

Our guide to [starting Outlook in Safe Mode and creating a new profile](/articles/outlook-safe-mode-new-profile/) walks through the process step by step. Testing Safe Mode first is worthwhile too, as a faulty add-in can trigger sign-in problems.

## Step 7: Work accounts – ask IT about authentication settings

> **Warning:** this step involves the Windows Registry. Mistakes in the registry can stop programs or Windows from working properly. On a work PC, leave it to your IT team.

In some organisations, Outlook keeps prompting for a password because it isn't using **Modern Authentication**, the sign-in method Microsoft 365 expects. Microsoft documents a specific case: when Outlook connects to a mailbox on an on-premises Exchange server as well as one in Microsoft 365, or the mailbox was moved to Microsoft 365 from such a server. Outlook can then limit itself to older sign-in methods and send passwords instead of using Modern Authentication.

Microsoft's fix is a registry value that makes Outlook use Modern Authentication for its web services. After backing up the registry and closing Outlook, an administrator creates this DWORD value and sets it to **1**:

```text
HKEY_CURRENT_USER\Software\Microsoft\Exchange
AlwaysUseMSOAuthForAutoDiscover = 1
```

Organisations can also have sign-in policies that require you to sign in again regularly, so if every colleague is affected at once, report it to IT rather than changing settings yourself.

## If you suspect someone else has your password

If the prompts started after you received a suspicious email, or you see sign-in alerts you don't recognise, treat it as a security issue rather than a technical fault. Change your password from a device you trust and follow our guide on [what to do if your email account is hacked](/articles/email-account-hacked-what-to-do/).

## Conclusion

Repeated password prompts in Outlook are almost always caused by a mismatch between the password Outlook is using and the one your provider expects. Start by confirming the password works in a browser, then check for hidden sign-in windows, clear the old details from Credential Manager and update the password stored for IMAP or POP accounts. If your provider uses two-step verification, an app password may be needed. A new Outlook profile fixes most remaining cases, and for work accounts your IT team can check authentication settings. If email has also stopped arriving, our guide to [Outlook not receiving or syncing email](/articles/outlook-not-receiving-emails/) covers the next steps.
