---
title: Undo AI changes and reopen chats
description: Take your project back to before an AI request with a checkpoint, start a fresh session, and reopen any past chat.
sidebar_label: Undo and history
keywords: [restore checkpoint, reapply checkpoint, replay checkpoint, undo AI, revert AI changes, undo, new session, new chat, chat history, all sessions, session limit reached, long session]
---

Most of what Nowa AI does can be undone with a click. When it changes your screens, logic or other files, Nowa saves a checkpoint for that request: restore it to put things back the way they were, and reapply it if you change your mind. Your past conversations are kept too, so you can pick any of them up again later.

Checkpoints undo Nowa AI's work. To undo a change you made yourself on the board, press <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd>. See [Keyboard shortcuts](../reference/shortcuts.md).

## Restore a checkpoint

:::warning
Restoring a checkpoint also undoes every later request in the same session. It puts each file the AI touched back to its earlier version, so edits you made yourself to those files after the request are lost. **Reapply Checkpoint** brings back only the AI's version of them.
:::

1. Find the AI reply that made the changes you want to undo. Above it is a bookmark icon and a dotted line.
2. Hover the dotted line. The **Restore Checkpoint** button appears.
3. Click **Restore Checkpoint**. The **Undo This Request?** dialog lists every file that goes back, so you can see what will change. When later requests in the chat go too, its title counts them, such as **Undo 3 Requests?**.
4. Click **Continue**. Click **Cancel** to leave everything as it is.

![A conversation in the Assistant panel: the user message (answers to Nowa AI's questions about a coffee shop app), then the checkpoint line (highlighted) with the bookmark icon, the dotted line and the Restore Checkpoint button that appears when you point at the line, above the reply's activity lines: Thought it through, Explored your project and made 2 changes, Updated your app's code.](/img/docs/ai/ai-undo-1.png)

![The Undo This Request? dialog opened with Restore Checkpoint: a line saying the request is undone and the files go back, edits you made to them since are lost, your messages stay and Reapply Checkpoint brings the AI's changes back; the list of the files that request changed (highlighted), starting with README.md and lib/components/category_chips.dart; and the Cancel and Continue buttons (highlighted).](/img/docs/ai/ai-undo-2.png)

Your project goes back to how it was before that request, and files the request created are deleted. The messages stay in the conversation, so you can reread what you asked and try a clearer prompt.

## Reapply a checkpoint

Changed your mind? After a restore, the same line shows a redo icon.

1. Hover the line.
2. Click **Reapply Checkpoint**. Your project goes back to how it was right after that request.

Requests after the one you reapply stay undone until you reapply them too. To bring everything back, reapply the last request.

A few rules apply to checkpoints:

- A checkpoint exists only for replies that edited, moved or renamed code or files, or saved an image. Package changes, downloaded fonts, setting up your app's languages, Git commands, Figma imports and changes made in your Supabase project aren't recorded, so a restore leaves them in place.
- The buttons are disabled while Nowa AI is working.
- Checkpoints are saved with your project, but they're an undo button, not a backup: they aren't included when you save your project's history with Git or GitHub. Working in the code? See [What Nowa adds to your code](../code/generated-code.md#project-files).
- They aren't available in the [playground](../get-started/playground.md) or in a public project you open as a guest.

## Start a new session

A new session starts a clean conversation in the same project. Nowa AI still sees your whole project. It only forgets the earlier chat, which helps when you move on to an unrelated task, because old context can't muddle the new one.

1. Click **+** in the panel header. Its tooltip is **New chat**.
2. The conversation clears. Your project doesn't change, and the old conversation stays in **Chat history**.

You can start a new session while Nowa AI is working: the chat you leave keeps going in the background. The button does nothing on an empty chat.

Nowa also nudges you when it's time. When a session gets long, a note appears above the chat field: "This session is getting long. For better results, start a new session and continue there." Click the **Start new session** icon, or the **Dismiss** icon to keep going.

If the conversation fills up completely, the chat shows **Session Limit Reached**. Nowa AI can't take more messages in that session, so click the **Start new session** icon to continue building. Your project and its checkpoints stay as they are.

## Reopen a past chat

When you open a project, Nowa starts a new chat, and your earlier ones wait in **Chat history**. To carry on with one:

1. Click the **Chat history** icon (the clock) in the panel header. The project's chats slide in over the conversation.
2. Click a session. Nowa loads it, and the chat shows "Please wait a minute while we load this conversation..." meanwhile.
3. Keep chatting from where it ended. Nowa AI remembers that whole conversation.

Each row shows the session's name and when it was last active, such as "Just now", "Yesterday" or "3 days ago". A session that has no name yet shows **New Chat**. Click **Load More** to show more sessions, 25 at a time. To close the list without opening a session, click beside it or click **Chat history** again.

History belongs to the project, and Nowa stores it on its servers. You can open a session while Nowa AI is working on another one: that chat keeps going in the background, and the list shows a spinner next to it, with the tooltip **Running**. When chats are running in the background, the **Chat history** icon shows a dot and its tooltip says how many. When you reopen a session, its checkpoints show again where the project still holds them.

## Next steps

- [Write prompts that work](prompting.md): what to do when a result isn't right.
- [Chat with Nowa AI](chat.md)
