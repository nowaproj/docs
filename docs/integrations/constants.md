---
title: Keys and constants
description: Keep your keys, IDs and fixed values in one place, and use them anywhere in your app.
sidebar_label: Keys and constants
keywords: [constants, custom constants, API key, keys, secrets, AppConstants, publishable key, client ID, settings]
---

Constants are the fixed values your app needs, such as a publishable key, a client ID or a web address you use in several places. Nowa keeps them together on one page, so you can see and change them without hunting through your project. Change one there, and every place that uses it picks up the new value.

Constants ship inside your app, so anyone who has the app can read them. See [Keep secrets out of your app](../guides/data-and-state-tips.md#keep-secrets-out-of-your-app).

## Open the Constants page

1. Open the account menu (your avatar at the bottom of the left sidebar) and click **Project settings**, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>,</kbd>.
2. Under **General**, click **Constants**.

## What's on the page

- **Integration sections.** Some integrations keep their values here, in a section named after the integration: **Stripe** (**Publishable Key**, **Merchant Name**, **Country Code**), **RevenueCat** (**Apple API Key**, **Android API Key**, **Web API Key**) and **Google Sign-In** (**Web Client ID**). A section appears once you turn the integration on. Changing a value here also changes it on the integration's own page, and the other way round.
- **Custom Constants.** Your own constants, plus values Nowa adds for you. Connecting Supabase, for example, adds `supabaseUrl` and `supabaseAnonKey`.

Constants you add here hold text. A constant that holds something else, such as a number, `true` or `false`, or a color, shows its value as code (`26.0`, for example), and you type a new value the same way. Keys that only your Android, iOS or web app settings need aren't listed here: Google Maps, AdMob, Deep Links and the Google Sign-In **iOS Client ID** keep theirs on their own pages under **Project settings** → **Integrations**. See [Connect data and services](./index.md). Working in the code? See [What Nowa adds to your code](../code/generated-code.md#constants).

## Change a value

1. Click the field and type the new value.
2. Press <kbd>Enter</kbd> or click the send icon (**Submit**). A check mark shows the value is saved.

Nothing saves when you click away, so press <kbd>Enter</kbd> before you leave the field.

## Add your own constant

1. Under **Custom Constants**, click **+** (**Add custom constant**).
2. Type a **Name** and a **Value**. Use letters, numbers and underscores, starting with a letter or an underscore, for example `weatherApiKey`.
3. Click the check mark (**Confirm**) or press <kbd>Enter</kbd>. To back out, click the X (**Cancel**).

![The Constants page in Settings, with the General list (Project Details, Deployment, Permissions, Git, Constants) and the Integrations list on the left, and the page description on the right. The Custom Constants section (highlighted) shows its plus button and one custom constant: the name weatherApiKey, the value demo-key and a remove (X) button.](/img/docs/integrations/integrations-constants-1.png)

If you type a name that already exists, its value is replaced. Nowa shows an error under the row when a name isn't valid. To delete one of your own constants, click the X (**Remove**) at the end of its row. Values in an integration's section have no **Remove** icon.

:::tip[Or ask Nowa AI]
In **Agent** mode, try: "Add a constant called weatherApiKey and use it in my weather request." When Nowa AI changes your constants, a **Constants updated** card appears in the chat. Click **Open Constants** to review the values.
:::

## Use a constant

Stripe and RevenueCat read their keys from here by themselves, so there's nothing to connect. To use one of your own constants, write a short expression with its name. Nowa groups all your constants under the name `AppConstants`:

1. Click the label of a widget's property in **Details**, or of a field in a Circuit step, and choose **Custom Expression...**. In Circuit, **Add Custom Expression** does the same for a new step.
2. Type `AppConstants.` followed by the constant's name, such as `AppConstants.weatherApiKey`, and click **Eval**.
3. Click the back arrow to close the dialog. The property or field now uses your constant's value.

See [Build logic in Circuit](../logic/circuit.md) and [Write your own expression](../logic/expressions.md#custom-expression).

:::warning
Constants are built into your app, so anyone who has the app can find them. The page describes itself as a place for "Secret keys", but everything on it ships with your app. Use it for values meant to be in an app, like a publishable key. Never put server secrets here, such as a Stripe secret key or a database password. The Stripe integration keeps its secret key in Supabase instead.
:::

## Next steps

- [Connect data and services](./index.md)
- [Connect a REST API](./rest-api/index.md)
- [Project settings](../account/project-settings.md)
