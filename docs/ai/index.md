---
title: How Nowa AI works
description: Nowa AI is a full agent that designs screens, writes logic and sets up your app while you watch every step on the board and stay in control.
sidebar_label: How it works
keywords: [Nowa AI, AI assistant, AI agent, AI chat, how to use Nowa AI, prompt, vibe coding, build an app with AI, design mode, plan mode, agent mode, think mode, AI credits, AI usage, tokens]
---

Tell Nowa AI what you want in plain words, and it builds it right in your project: screens, logic, data, images and fixes. You watch every step happen on the board, and you stay in charge the whole time. Change anything it makes by hand, ask for more, or undo a whole request. What it builds is your real app, and it belongs to you: the same app you edit visually, test and publish.

## Open the AI Assistant

The **AI Assistant** panel is already open on the left when you open a project. If you closed it, click the **Assistant** icon at the top of the left sidebar, or press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>1</kbd>. The same shortcut hides it again when you want more room for the board.

![The AI Assistant panel on first open, with the left sidebar: the Assistant icon (highlighted) at the top, the header with the Chat history (clock) and New chat (+) buttons (labeled) and the Options (three dots) button, the suggestion chips, and the chat field (highlighted) with the Agent and thinking-level chips, Add context, Supabase, Figma and Send.](/img/docs/ai/ai-index-1.png)

The panel has three parts:

- **Header**: the **Chat history** icon (the clock) on the left opens your past sessions and shows a dot while other chats run. Next to it is **AI Assistant**, or the name Nowa AI gives your session once it gets going (a session is one conversation). **+** (**New chat**) starts a new session, even while Nowa AI is busy. **⋮** (**Options**) opens **Custom Instructions**, plus **Connect External Agent** if your plan includes it.
- **Conversation**: your messages, Nowa AI's replies, and a line that shows what it's doing, then sums up its steps.
- **Chat field**: where you type. Under it are the mode chip (it shows the mode and the thinking level, like **Agent · Thinking**), **+** (**Add context**), the Supabase and Figma connector icons, and **Send**.

:::note
You can try the editor in the [playground](../get-started/playground.md) without an account, but Nowa AI needs one. The first time you send a message there, Nowa asks you to sign in.
:::

## How a request goes

Most requests follow the same rhythm, whether you're starting a new app or polishing one screen.

1. **Pick a mode.** **Design** shapes how your app looks and flows, **Agent** can do everything, from design to working features, and **Plan** helps you think a big change through first. More on modes below.
2. **Describe what you want** and press <kbd>Enter</kbd>. To change one part of a screen, click it on the board first, so Nowa AI knows exactly what you mean.
3. **Watch the steps.** If Nowa AI asks you something in a **Questions** card, or wants your OK for a connector action in an **Approval Required** card, answer it so it can carry on.
4. **Check the result** on the board, or click **Play** on a screen to tap through it.
5. **Keep going.** Ask for the next change, fix small things by hand, or click **Restore Checkpoint** to undo the whole request and try again.

You don't need to save in between: Nowa saves your project automatically when a request finishes. For tips on what to type, see [Write prompts that work](prompting.md).

## What Nowa AI can do

Ask in plain language, the way you'd explain it to a teammate. Nowa AI decides which steps to take, and each one shows up in the conversation, so you always see what it's doing. **Agent** mode can do all of this, while **Design** and **Plan** use only part of it.

| Area | What it does |
|---|---|
| Understand your project | Reads your screens, components and logic to find what to change. For broad questions, it looks at several parts of the project at once. When it needs something newer than what it knows, such as a package's latest docs, it searches the web. |
| Build the app | Creates and changes screens, components, data models (the shape of your data, such as a recipe with a title and a photo) and functions (the steps behind a button or a screen). New screens are placed on your board when a board is open. |
| Change what you selected | Edits exactly the widget you selected on the board. |
| Edit project files | Changes other files in your project when a feature needs it, such as your app's iOS and Android setup, and creates new ones. It also moves and renames files and folders, and keeps everything that uses them working. |
| Check its work | Reads the problems Nowa finds, runs a full code check, checks how the screens it built look at phone and tablet sizes, and reads the logs of your running app and of a failed cloud build or web publish. Run the app first, so there are logs to read. |
| Packages | Adds or removes packages: ready-made add-ons from pub.dev, such as charts or maps. See [Add packages](../code/packages.md). |
| APIs | Connects your app to an online service. It can look up the service's docs, sends the real request to see what comes back, then writes the code and creates data models for the answer, so your screens can show it. Pasting the example request from the docs (a cURL command) still helps. |
| Git | In **Agent** mode, commits your changes, shows your history and what changed, switches and merges branches, and reverts a commit, when you ask. Discarding changes, deleting branches, pushing and pulling stay with you, in the **Git** panel. See [Use Git](../code/git.md). |
| Fonts and images | Downloads a Google Fonts family into your project. Saves an image you attached to your project's images, so your app can use it. |
| Backend and design files | With a connector turned on, builds your Supabase backend or brings in images, icons, colors and text styles from Figma. See [Connect Figma and Supabase to Nowa AI](connectors.md). |
| Stay organized | Asks you questions, keeps a **Tasks** list on long requests, writes a plan in Plan mode and suggests next steps. |

## Choose a mode and a thinking level

The mode chip at the bottom of the chat field tunes how Nowa AI works. The mode decides what it's allowed to change, and the thinking level decides how much it thinks before it acts.

| Mode | Use it to |
|---|---|
| **Design** | Create or refine the look and flow without logic. Screens, navigation and theming are built with demo data. |
| **Plan** | Plan complex tasks before building. Nowa AI explores your project, asks questions and writes a plan, and changes nothing. |
| **Agent** | Do everything, from design to functionality. |

The thinking level trades speed for reasoning. **Instant** is the fastest, **Thinking** is balanced and the default, and **Deep Thinking** adds extra reasoning for complex tasks. **Thinking** and **Deep Thinking** need a paid plan. You pick the level with the slider in the mode menu, for every mode.

Not sure which to pick? [Design, Plan and Agent modes](modes.md) walks you through each one.

## Use Nowa AI and the visual editor together

Nowa AI and your own hands work on the same app, so mix them freely.

- **Select to point.** Click a widget or screen on the board and it's attached to your next message, so "make this button rounder" lands in the right place. See [Give Nowa AI context](context.md).
- **Watch it happen.** Changes appear on the board while Nowa AI works, so you can see the result take shape.
- **Edit by hand any time.** What Nowa AI builds is normal Nowa content. Tweak it in the **Details** panel, the **Outline** or code mode, then ask for more. Nowa AI works from your latest version.
- **Undo a whole request.** If you don't like a result, use **Restore Checkpoint** to undo that request's changes. See [Undo AI changes and reopen chats](undo-and-history.md).

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/docs/ai/ai-index-video.mp4" type="video/mp4" />
</video>

## Where else Nowa AI shows up

You'll also meet Nowa AI outside the panel, usually right where you need a hand.

- **Dashboard**: describe an app in **What do you want to build?** and click **Build it**. Nowa creates the project and starts the AI for you. See [Build your first app](../get-started/first-app.md).
- **Errors**: **Fix with AI** appears when the embedded preview can't start or a web deployment fails, and **Explain with AI** appears on a failed build step. Each hands the problem to the chat, so you don't have to copy anything yourself: the error log, or for a failed build, the build itself, whose whole log Nowa AI then reads. See [Run your app](../test/run.md) and [Build history and logs](../publish/builds.md).
- **Supabase backend setup**: when a template's backend is ready, **Connect app with AI** opens the **AI Assistant** panel, turns on the Supabase connector and sends a ready-made prompt. If setup stopped, the button is **Fix with AI**. See [Manage your Supabase backend](../integrations/supabase/backend.md).
- **Your phone**: the mobile layout has its own AI chat. See [Use Nowa on your phone](../get-started/mobile.md).
- **Your own agent**: Claude Code, Claude Desktop and Cursor can build in Nowa too. See [Connect your own AI agent](external-agent.md).

## Usage and credits

Nowa AI runs on your plan's AI credits. When you start to run low, a **% used** indicator appears just above the chat field, so it doesn't catch you by surprise. After a request finishes, an info icon in the panel header shows the session's token counts when you point at it (tokens are the small pieces of text Nowa AI reads and writes). Click it for **Details**: what the session used, and **Global Usage**, which opens your account's usage page. If you run out, the chat tells you and offers ways to continue.

For plans, extra credits and billing, see [Plans, billing and AI usage](../account/plans-and-usage.md). To see which features depend on your plan, see [What your plan includes](../account/plans-and-usage.md#what-your-plan-includes). For what each plan includes and costs, see [nowa.dev/pricing](https://nowa.dev/pricing).

## Next steps

- [Write prompts that work](prompting.md): how to describe your app, iterate, and get back on track when a result isn't right.
- [Chat with Nowa AI](chat.md): send requests, follow every step and recover from errors.
- [How designing works](../design/index.md): refine what Nowa AI builds, by hand.
- [Build a great app](../guides/index.md): a complete walkthrough and tips for design, Nowa AI, data and shipping.
