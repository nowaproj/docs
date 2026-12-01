---
title: Set up routes in the Router panel
description: Add and arrange your app's routes, choose the screen that opens first, and send signed-out people to a login screen with redirect logic.
sidebar_label: Routes and the Router panel
keywords: [Router panel, Router Settings, routes, route, Add Route, Add sub-route, Router Configuration, Initial Location, Redirect Logic, "Remove # in URLs", Enable GoRouter, New Router System, migrate to GoRouter, first screen, start screen, home screen, login screen, signed in, stay signed in, protect a screen, login redirect, splash screen, launch screen, redirect, route guard, isUserSignedIn, currentSession]
---

The Router panel is the map of your app: it lists every route, the path that opens each screen. Here you add and arrange routes, choose which screen opens first, and send people somewhere else when a screen shouldn't open for them yet, such as the home screen before they've signed in.

It works in GoRouter projects, which all new projects are. Older projects use the Navigator instead: see [Older projects that use the Navigator](#switch-an-older-project-to-gorouter). To open one screen from another, see [Navigate between screens](./navigation.md).

## Open the Router panel

Select any screen by clicking its title on the board. In **Details**, click the route icon (**Open Router Editor**) next to **Route Settings**. **Router Settings** opens in the workspace with your routes on the left and the selected route's settings on the right.

![The HomePage screen selected on the board, and Details scrolled down past Group, Safe Area and Screen to Route Settings: Path /home-page, Route Parameters and This is the home screen. The route icon (Open Router Editor) next to Route Settings is highlighted.](/img/docs/logic/logic-router-2.png)

## Add, nest and delete routes

In the **Routes** list:

- Click **+** (**Add Route**) and choose **Route** to add a route. Select the new `/` route, then set its **Path** and pick its screen from the name next to **Screen**.
- Hover a route, click **+** (**Add sub-route**) and choose **Route** to nest a route inside it, such as a recipe's detail route inside the recipe list's route. To move a route, drag it onto another route to nest it, or onto a route's top edge to place it at that route's level. A moved route goes to the end of its new list.
- Right-click a route and choose **Delete route**. A **Remove Route** dialog warns that the route's child routes go too.

## Edit a route

Select a route to edit it:

| Setting | What it does |
|---|---|
| **Path** | The route's own path, which can contain parameters like `:id`. **Full Path** shows it with its parents' paths. |
| **Screen** | The screen the route shows. Click it to pick another one. The bolt button (**Edit Function**) opens, in Circuit, the logic that builds the screen. |
| **Route Parameters** | Path and query parameters as chips. Path chips carry a red `*`. Right-click a chip to **Rename** or **Delete** it. |
| **Screen Parameters** | The screen's own params, shown when it has any. Drag a chip onto one to feed it. |
| **Redirect Logic** | A function that can send people elsewhere, for example to a login screen. Click **+** (**Add Redirect Logic**), then the bolt button that takes its place to open it in Circuit. |

## Set options for the whole app

Click the gear (**Router Configuration**) for app-wide settings:

| Setting | What it does |
|---|---|
| **Initial Location** | The path the app opens first. It must start with `/`. |
| **Redirect Logic** | A redirect that runs for every route. |
| **Remove # in URLs** | Removes the `#` from your web app's addresses, so a page reads `/settings` instead of `/#/settings`. |

## Start on the login screen or the home screen {#start-on-login-or-home}

People who signed in once shouldn't have to log in every time they open your app. Give your home screen's route **Redirect Logic** that checks whether someone is signed in and sends everyone else to the login screen.

**Redirect Logic** is a small function that runs before the screen opens and answers one question: should this person go somewhere else? It returns a path, such as `/login-page`, to send them there, or nothing (`null`) to let the screen open. Its top node shows `context` and `state`: you won't need `context` here, and `state` tells it where the person is heading. A new one returns nothing, so it lets everyone through until you add a condition.

Before you start:

- Your project uses GoRouter, as every new project does. Its screens show **Route Settings** in **Details**.
- Sign-in works. See [Sign users in with Supabase](../integrations/supabase/auth.md) or [Sign users in with Firebase](../integrations/firebase/auth.md).
- Your home screen and your login screen each have a path, such as `/home-page` and `/login-page`. See [Name the route](../design/screens.md#name-the-route). Screens from the **Authentication Template** start without one: see [Start from a template](../design/templates.md).

1. Select your home screen and check that **Details** says **This is the home screen**. If it doesn't, click **Make home screen**.
2. In the same **Details**, click the route icon (**Open Router Editor**) next to **Route Settings**, then select the route that shows your home screen.
3. Next to **Redirect Logic**, click **+** (**Add Redirect Logic**). A bolt button takes its place.
4. Click the bolt button (**Edit Function**). Circuit opens in a floating panel, on a `redirect` node that already has a **Return** under it.
5. Hover the dot under the top node, click **+** and choose **Add If statement**.
6. In **Details**, click the **Condition** label and link a check that tells you whether someone is signed in:
   - **Firebase:** open **FIREBASE** and click `isUserSignedIn`, or type its name in the search box.
   - **Supabase:** Nowa has no ready-made check, so you type a short one. Click **Custom Expression...**, replace the text in the box with `Supabase.instance.client.auth.currentSession != null`, press <kbd>Enter</kbd>, then click the back arrow to close the box. It asks Supabase whether there's a signed-in session, which is empty when nobody is signed in. You can also ask Nowa AI to set this up (see the tip below).
7. Click the dot in the **False** branch, choose **Add Return**, and set **Return** to your login screen's path, such as `/login-page`. Leave the **True** branch empty.
8. Close Circuit with **×**.

![The Circuit floating panel for a route's Redirect Logic: the redirect node, then an If Statement checking isUserSignedIn with a Return in the False branch and an empty True branch (highlighted), and the Details pane showing the Condition, FirebaseService().isUserSignedIn() (highlighted).](/img/docs/logic/logic-router-1.png)

That's it: a signed-in person now opens the home screen, because the **Return** node below the **If** still returns nothing. Anyone else goes to `/login-page`. Your login screen should open the home screen when sign-in works, and a sign-out button should open the login screen: the two sign-in pages above show how.

Add the same **Redirect Logic** to every other screen that needs sign-in. The app-wide **Redirect Logic** under **Router Configuration** runs for every route, including the login screen, so it's simpler to give each route its own.

### Stay signed in between launches

Nowa starts Supabase and Firebase for you as your app opens, before the first screen shows, with their standard settings. With those settings, Supabase remembers the session on the device and restores it when the app starts, and Firebase does the same in the browser for a web app. So the check finds the person who signed in last time. For Firebase on a phone, confirm it with the test below.

### Test it

Run the app, sign in, close it and open it again. The home screen should open without the login screen. See [Run your app](../test/run.md#run-your-app) or [Run on a device or emulator](../test/devices.md). **Play** doesn't sign in to Firebase, and `isUserSignedIn()` returns false there, so test in the real app: see [Test sign-in in Nowa](../integrations/firebase/auth.md#test-sign-in-in-nowa).

:::tip Or ask Nowa AI
In **Agent** mode, try: "When the app opens, show the home screen if someone is signed in, and the login screen if not." For Supabase, you can also ask for a function next to your Supabase sign-in functions that tells you whether someone is signed in. Open the result in the Router panel to check it. See [Design, Plan and Agent modes](../ai/modes.md).
:::

## Fix route problems

Nowa lists route problems, such as two routes with the same path, a route without a screen to show, or an initial location with no route, in the **Problems** console. See [Find and fix problems](../test/problems.md).

## Older projects that use the Navigator {#switch-an-older-project-to-gorouter}

Older projects, and one saved from the **Simple app** [playground](../get-started/playground.md), use Flutter's Navigator instead of GoRouter. Their screens have no **Route Settings** and there's no Router panel: you open a screen by picking it in a **Navigator** node, as in [Use the Navigator](./navigation.md#use-the-navigator). Nowa has no option to switch an existing project to GoRouter, so deep links, real web addresses with a working back button and redirects such as a login check need a GoRouter project, such as any project you create from the dashboard.

## Next steps

- [Navigate between screens](./navigation.md): open screens from a tap and pass data to them.
- [Deep links](../integrations/deep-links.md): open your app from a link.
