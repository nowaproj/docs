---
title: Build history and logs
description: Start Android and iOS builds, follow their progress, download the files and read the log of every step when a build fails.
sidebar_label: Build history
keywords: [build, builds, build history, logs, artifacts, start new build, active build, latest build, cancel build, init repository, explain with ai, failed build, cloud build, steps, apk, aab, ipa, branch, codemagic]
---

Every Android and iOS build runs in Nowa's cloud and leaves a record. Start a build, watch it move through its steps, then download the files it made. If something goes wrong, the log of each step shows exactly where, and Nowa AI can help you read it.

<Badge type="cloud" /> <Badge type="paid" />

## Start a build

1. Open the account menu (your avatar at the bottom of the left side bar), click **Project settings** → **Deployment** and open the **Android** or **iOS** tab. On **Android**, **Debug mode** decides which build you start and which builds you see: debug and release builds are listed separately. It's off whenever you open the page from **Project settings**, so turn it on to see your debug builds.
2. In **Start New Build**, pick a **Branch**. It starts on the branch you have checked out.
3. Click **Build**. Above the button, Nowa reminds you: "Starting a build will commit all changes to the selected branch."

A branch is a named line of saved versions of your project, kept with Git. The build starts from the branch you pick, and starting it saves all your changes to that branch, so the build includes everything you've done so far. Leave the default, the branch you have checked out, unless you work with several branches. To create or switch branches, see [Work with branches](../code/git.md#work-with-branches).

If **Branch** shows **Init Repository** instead of a menu, your project has no Git repository yet. Click **Init Repository** once, and Nowa selects the checked-out branch for you. Until then, the Android and iOS rows of the **Deploy** menu read **Needs a connected repository**.

You can also click **Deploy** in the top bar, then **Deploy** on an Android or iOS row. That builds the branch you have checked out.

Before an Android build of the branch you have checked out, Nowa checks that its Android build files suit the Flutter version it builds with. If they're too old, **Your Android files need updating** asks first: **Update** brings them up to date and the build goes ahead, and **Cancel** stops it without changing anything. A very old project gets new files instead, and the dialog warns that changes made to them by hand will be lost.

When **Build** is off, hover over it to see why:

| Hint | What to do |
|---|---|
| Finish the workflow configuration above | Save the signing key on **Android** (with **Debug mode** off), or the certificate and App Store Connect credentials on **iOS**. An error icon next to **Start New Build** also reads "Missing configuration. Check your workflow settings above". |
| A build is already running | Wait for it, or click **Cancel** on the **Active Build** card. |
| Select a branch to build from | Pick a branch, or click **Init Repository**. |
| Loading the workflow status… | Wait a moment. |

Your plan sets how many builds you can run. When the allowance is used up, **Time to level up** appears with the message "Your build quota has been used up. Please upgrade your plan to continue using this feature." See [Plans, billing and AI usage](../account/plans-and-usage.md).

## Follow a build

While a build runs, the card is called **Active Build**. It shows the current status and a **Cancel** button. Nowa checks the status every few seconds, so you don't need to refresh.

Along the way the status reads **Queued**, **Waiting**, **Initializing**, **Preparing**, **Fetching**, **Building**, **Testing**, **Publishing** or **Finishing**. It ends as **Finished**, **Failed**, **Canceled**, **Skipped** or **Timeout**. A build can wait in **Queued** or **Waiting** for a while before it starts. You don't have to watch it: you can close Nowa in the meantime, and the build keeps going in the cloud.

The **Deploy** button in the top bar reads **Deploying** while a build runs, and the build's row in the **Deploy** menu shows the same status.

## Read the results

When a build ends, the card is called **Latest Build**. Click its header to open or close it.

- **Build Info** shows the build's ID, **Status**, **Branch**, **Started** and, once it has finished, **Duration**.
- **Artifacts** lists the files the build produced, such as your Android `.apk` and `.aab` or your iPhone `.ipa`. Click a file to download it in your browser. Download links are short-lived. If one stops working, open the build again from **History** to reload its files.
- **Steps** lists each stage with a status icon and how long it took. Click a step to read its log, the running record of what the build did.

![The Latest Build card of a finished Android debug build: Build Info with the build ID, Status Finished, Branch main, Started and Duration, the app-debug.apk file under Artifacts (highlighted), the Steps list with a check mark and duration for each stage and the Publishing step open on its log (highlighted), and the History list below with one finished build and the 1 of 1 page counter.](/img/docs/publish/publish-builds-1.png)

## When a build fails

A failed build doesn't break anything in your project. Find the cause, fix it and build again.

1. Find the step with the red icon under **Steps** and click it to read the log.
2. Click **Explain with AI**. Nowa AI reads the build's log itself and is asked to find the cause, fix your project and tell you when to build again. On a failed **iOS code signing** step, it's asked to explain the problem and how to fix it instead. You can also ask it in the chat why your last build failed. See [How Nowa AI works](../ai/index.md).
3. On a failed **iOS code signing** step, click **Documentation** for help with your [distribution certificate](./ios.md#apple-distribution-certificate).
4. Fix the problem, then click **Build** again.

## Browse past builds

**History** lists your builds, newest first, with a status icon and how long ago each one started. Click a row to open **Build Details**, which shows the same **Build Info**, **Artifacts** and **Steps**. Use the arrows and the page counter, such as 1 of 3, to move through the list. Before your first build, the list reads "No builds yet".

## What runs behind the scenes

Builds run in Nowa's cloud. When you start one, Nowa commits your changes (saves them as a new version) to the branch you pick, and the build starts from that branch. Each build uses the Flutter, Java and Xcode versions your version of Nowa was tested with, the same Flutter that runs your app in Nowa. A newer Flutter or Xcode reaches your app with a Nowa update, never by surprise. The build steps themselves are written in a settings file in your project, `codemagic.yaml`. Nowa takes care of it, so you can leave it as it is.

If that file ever gets broken, for example after an edit in code mode, Nowa shows a red error bar when you open it in code mode. Click **Reset to default** on the bar to put the default build steps back.

## Next steps

- [Publish to Google Play](./android.md): create a signing key and upload your release.
- [Publish to the App Store](./ios.md): save your Apple credentials and send builds to App Store Connect.
- [Find and fix problems](../test/problems.md): clear errors before you build.
