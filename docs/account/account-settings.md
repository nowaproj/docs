---
title: Account settings
description: Update your name and photo, change your email or password, connect Figma, find Nowa's terms and privacy policy, log out, or delete your account.
sidebar_label: Account settings
keywords: [account, profile, account details, account menu, change email, change password, delete account, connected accounts, Figma, log out, logout, sign out, settings, General Settings, privacy, privacy policy, terms, data ownership, my data]
---

Account settings is the one place for everything about you in Nowa: your profile, how you sign in, the accounts you've connected, your plan and your editor setup. These settings belong to you rather than to one project. For a single project's name, icon and keys, see [Project settings](./project-settings.md).

## Open account settings

- On the dashboard, click **Settings** in the sidebar.
- In a project, click your avatar at the bottom of the left side bar to open the account menu, then **Account settings**. The same menu has **Project settings** and **Log out**.

The window has two groups. In a narrow browser window, such as on a phone, it opens as a full-screen list of the account pages instead.

| Group | Page | What's there |
|---|---|---|
| **Account settings** | **Account details** | Your profile, email, plan (**View plans** opens the [list of plans](./plans-and-usage.md#change-plan)), password, **Log out**, account deletion and connected accounts. This page. |
| | **Billing** | Your plan, **Adjust Plan**, **Extra AI Usage** and **Invoices**. See [Plans, billing and AI usage](./plans-and-usage.md). |
| | **Usage** | How much of your plan's usage you've used, and **Extra AI Usage**. See [Plans, billing and AI usage](./plans-and-usage.md). |
| | **Organization** | Only while an organization is picked on the dashboard: its seats, members and workspaces. See [Organizations](./workspaces.md#organizations). |
| **Editor settings** | **Local setup** | Desktop app only: where Nowa finds Flutter (the free toolkit that builds and runs your app on your computer), your default projects folder and VS Code. See [Install the desktop app](../get-started/desktop-app.md). |
| | **Git** | Your GitHub connection and Git sign-in details, used to keep your projects' history on GitHub. It needs a plan that includes GitHub. See [Connect GitHub](../code/github.md). |

![The account settings window opened with Settings in the dashboard sidebar. The list on the left (highlighted) has the Account Settings group (Account Details, Billing, Usage) and the Editor Settings group (Local Setup, Git). Account Details shows First Name, Last Name, Email with the Change Email button, Password with Change Password, the red Delete Account button, and Connected Accounts with Figma and Connect. The last name and the email are blurred.](/img/docs/account/account-account-settings-1.png)

Nowa's editor has a single dark look. There's no light/dark switch and no interface-language setting. Your app's own light and dark themes are separate: see [Create and edit themes](../design/themes.md).

## Update your profile

1. Open **Account details**.
2. Edit **First name** or **Last name** and press <kbd>Enter</kbd>. Nowa doesn't save an empty name.
3. To change your photo, click the picture (**Upload new image**) and choose an image from your files.

A status line at the top right confirms each change, for example "Profile updated" or "Profile picture updated".

## Change your email {#change-email}

You can change your email if you signed up with an email address. If you use Google to sign in, **Account details** shows "Signed in with Google" instead of **Change email**, because your email comes from your Google account.

1. In **Account details**, click **Change email**.
2. Type the new address in **New Email** and click **Verify Email**. Nowa sends a one-time code to that address and says "OTP Code Sent on" followed by the address.
3. Type the code in the **OTP Code** box, which shows once the code is sent, and click **Verify OTP**. "Email verified" confirms the change.

The code goes to the new address, so it proves that address is really yours.

## Change or set your password {#change-password}

1. In **Account details**, click **Change password**. If your account has no password yet, for example because you signed up with Google, the button reads **Set password**.
2. Type your **Current Password** (only if you have one), then a **New Password** of at least 8 characters and **Repeat New Password**.
3. Click **Submit**.

If the two new passwords differ, Nowa says "Please make sure the passwords match". Forgotten your current password? Click **Restore Password** in the line "Forgot your Password?". Nowa opens **Reset your password**, where you enter your email and click **Send reset link**. You can also start from **Forgot Password?** on the sign-in page. See [Create your account](../get-started/create-account.md).

## Connect Figma {#connect-figma}

Already designed something in Figma? Under **Connected accounts**, the **Figma** row lets Nowa AI use your Figma account, for example to bring in images, icons, colors and text styles.

1. Click **Connect**. A **Waiting for Authorization...** dialog appears while you approve Nowa in your browser.
2. When it finishes, the row shows your Figma name and email, and the button reads **Disconnect**.

:::note
Connecting Figma doesn't work right now: no browser window opens, and the dialog closes with an error message. See [Known issues](../troubleshooting/known-issues.md#figma-connect).
:::

To disconnect, click **Disconnect**, then **Yes** under "Are you sure?". Nowa warns "You will need to reconnect to Figma if you want to use Figma features again." Using Figma from the chat is covered in [Connect Figma and Supabase to Nowa AI](../ai/connectors.md).

## Log out

- On the dashboard, click the logout icon next to your name in the sidebar (tooltip **Logout**).
- In a project, click your avatar at the bottom of the left side bar, then **Log out**.
- In **Account details**, click **Log out**.

Whichever you use, Nowa signs you out and opens the sign-in page. Your projects stay where they are, ready for the next time you sign in.

## Your data and privacy {#your-data-and-privacy}

Nowa's [Terms and Conditions](https://nowa.dev/terms-and-conditions/) govern your use of Nowa. Their "Content Ownership" section begins: "You retain ownership over all content created using our Service, subject to the terms and conditions laid out in these Terms." The [Privacy Policy](https://nowa.dev/privacy-policy/) explains what personal information Nowa collects, how it's used and the options you have to manage it. For questions about either page, email [team@nowa.dev](mailto:team@nowa.dev).

To keep your own copy of a cloud project's code, [download it](../publish/download-code.md) or [connect GitHub](../code/github.md), depending on your plan. A local project's files are already on your computer.

## Delete your account {#delete-account}

:::warning
Deleting your account is permanent. Nowa tells you "This action can not be reversed" and deletes all the resources listed on the next page.
:::

If you want to keep any of your work, [download your code](../publish/download-code.md) first. If you have a subscription, it's cancelled right away, so you won't be charged again.

1. In **Account details**, click **Delete account**.
2. Optionally write a reason under "Reason for deleting". If your account has a password, enter it.
3. Click **Delete Account**. Nowa checks what the deletion would remove.
4. On **Account Deletion Details**, read the **Resource Deletions** list. Click **Delete Account** again to confirm. You're signed out and the account is gone.

If Nowa can't delete the account yet, this page says "You can't delete your account, contact support for more information." and lists the reasons. See [Get help](./help.md).

## Next steps

- [Plans, billing and AI usage](./plans-and-usage.md)
- [Project settings](./project-settings.md)
- [Get help](./help.md)
