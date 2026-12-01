---
title: Chat with Nowa AI
description: Send requests, stop a run, follow every step the agent takes, and recover when something goes wrong.
sidebar_label: Chat
keywords: [chat, send, abort, stop, stop AI, suggestions, activity, steps, thinking process, created widgets, constants updated, suggested next steps, retry, service under load, bug report, report an issue, view raw data, new chat]
---

Type what you want, press <kbd>Enter</kbd> and watch Nowa AI work. Every step it takes shows up in the conversation, so you always know what changed and where, and you can step in at any time.

## Send a message

1. Click the chat field at the bottom of the **AI Assistant** panel and type your request.
2. Press <kbd>Enter</kbd> or click **Send**. Your message appears in the conversation and Nowa AI starts working.

To add a new line instead of sending, press <kbd>Shift</kbd>, <kbd>Ctrl</kbd> or <kbd>Cmd</kbd> + <kbd>Enter</kbd>. <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>Backspace</kbd> deletes the previous word.

If you've been editing in code mode, Nowa applies those edits before it sends your message, so Nowa AI works from your latest version. When the request finishes, Nowa saves your project automatically.

**Send** is disabled when the field is empty, while a request is stopping, and when your AI credits are used up. See [Plans, billing and AI usage](../account/plans-and-usage.md).

## Start from a suggestion

In an empty chat in **Plan** or **Agent** mode, Nowa shows six starter chips: **Summarize**, **Fix**, **Redesign UI**, **Add authentication**, **Use an API** and **Add more pictures**.

Click a chip to fill the chat field with a complete prompt, for example "Fix all errors in the project, including syntax errors, runtime errors, and logical errors." Edit it if you like, then send it. A chip never sends anything by itself, so it's safe to click one to see what it says. **Design** mode shows no chips, because describing your app is the only step there.

## Stop a request

If you see Nowa AI heading the wrong way, stop it rather than waiting. Click the red stop button, which sits where **Send** was. Its tooltip is **Abort**, and it changes to **Cancelling...** while Nowa AI stops. The reply then ends with what was cut short, such as "Stopped while building the Login screen", or with "You stopped this response."

Changes made before you stopped stay in your project. To undo them, see [Undo AI changes and reopen chats](undo-and-history.md).

## Add to a request while it runs

Thought of something while Nowa AI works? Type it and press <kbd>Enter</kbd>. Your message waits at the top of the chat field, next to a clock icon (**Queued**), and Nowa AI picks it up at its next step. Click **×** (**Remove**) to take it back. If the request stops before Nowa AI gets to it, your message goes back into the field.

## Run several chats at once

You can start something new without waiting. Click **+** (**New chat**) at the top of the panel, even while Nowa AI is busy: the chat you leave keeps working in the background. The **Chat history** icon shows a dot while other chats run, and in the list it opens, they show a spinner (**Running**). Chats take turns changing your project, and each keeps its own checkpoints. See [Reopen a past chat](undo-and-history.md#reopen-a-past-chat).

## Read the conversation

You don't need to follow every line, but the conversation tells you exactly what Nowa AI did, which helps when you want to check a result or undo it.

While Nowa AI works, a line under your message says what it's doing right now, such as "Looking at the Home page…", and after a while how long it has been at it. When it's done, the line sums up what it did, like "Built the Login screen and updated the Home page", and its reply follows.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/whats-new/3.15.0-ai-activity-line.mp4" type="video/mp4" />
</video>

- **Steps**: click the line to list every step, such as reading a file, building a screen, adding a package or downloading a font, with Nowa AI's thinking in between. On a step that changed a file, screen or component, click its **Open** icon to open it. A long list starts with **Show N earlier steps**.
- **Warnings**: a warning icon on the line means a change in it didn't work, so check it or ask again. A step that failed and then worked on a later try doesn't count.
- **Tasks**, **Questions** and plans: see [Design, Plan and Agent modes](modes.md).
- Connector steps, which read "Using" followed by the action's name, and **Approval Required** cards: see [Connect Figma and Supabase to Nowa AI](connectors.md#approve-what-a-connector-does).

To see the raw content behind any message, hover it and click **⋮** (**View Raw Data**). It's read-only, and mostly useful when you talk to support.

## Use what the agent created

When a request ends, Nowa shows what was created, so you can put it to use right away:

- **New screens** are placed on your open board automatically, to the right of the screens already there, and the board pans to them. This happens only when a board is the active tab.
- **Created Widgets** lists the other new widgets, such as components, or screens made while no board was open. Drag a thumbnail onto the board, or click it to open the widget. Click **×** to close the card.
- **Constants updated** appears when Nowa AI changed your app constants, the place for API keys and other secrets (an API key is a password-like code that lets your app use an online service). Click **Open Constants** to check them. See [Keys and constants](../integrations/constants.md).

## Pick a suggested next step

After a request, **Suggested next steps** shows up to three shortcuts above the chat field. Each has a short title, a line that says what you get, and a mode badge when it switches mode.

1. Click a row. It writes the prompt into the chat field and switches the mode if needed.
2. Edit the prompt if you want, then send it.

Nothing is sent until you do, so you can look before you commit. Click **×** (**Dismiss**) to hide the strip. It disappears while Nowa AI is working.

## Recover from errors

Sometimes a request fails partway, for example when your connection drops. Errors appear in the conversation, with a way to continue.

- **Retry**: click the refresh icon under an error. Nowa AI picks up where it stopped, with the work it already did, instead of starting over, and no new message is added. Long error messages have **Show more** and **Show less**, and a copy button next to Retry.
- **Service under load**: Nowa's AI service is busy, so Nowa retries your request for you, several times with growing waits. Click **Dismiss** to hide the notice. If the problem stays, try again later.
- **Server is not reachable** or **Server took too long to respond**: check your internet connection, then click **Retry**.
- **Session Limit Reached**: the session is full. Start a new session to keep going. See [Undo AI changes and reopen chats](undo-and-history.md#start-a-new-session).
- **You ran out of credits**: see [Plans, billing and AI usage](../account/plans-and-usage.md).

## Send a bug report

If a problem on Nowa's side blocks Nowa AI and it can't work around it, it prepares a technical report for the Nowa team. The card first says **Preparing issue report...**, then **Bug report ready - want to send it to the Nowa team?**.

1. Click **Report**. The support form opens with the report already filled in.
2. Review it and submit it. See [Get help](../account/help.md).

Nothing is sent until you submit the form. Reports are for problems with Nowa itself, not for bugs in your own app. To report a problem yourself, use **Report an issue** in the support panel. See [Report an issue](../account/help.md#report-an-issue).

## Next steps

- [Give Nowa AI context](context.md)
- [Undo AI changes and reopen chats](undo-and-history.md)
- [Write prompts that work](prompting.md)
