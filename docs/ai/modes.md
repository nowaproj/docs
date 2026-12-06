---
title: Design, Plan and Agent modes
description: Pick Design, Plan or Agent to decide whether Nowa AI sketches the look of your app, writes a plan for you to review, or builds everything.
sidebar_label: Modes
keywords: [design mode, plan mode, planning mode, agent mode, switch mode, thinking level, instant, thinking, deep thinking, think mode, make it real, implementation plan]
---

Nowa AI has three modes, and each one fits a different moment in building your app. **Design** shapes the look and flow first, **Plan** works out what to build before anything changes, and **Agent** does everything. You can switch between requests whenever you like, in the same conversation.

## Switch mode

1. Click the mode chip at the bottom left of the chat field. Its tooltip is **Switch mode**, and it shows the mode and the thinking level, like **Agent · Thinking**.
2. Choose **Design**, **Plan** or **Agent**. The chip shows the mode you picked, and the chat field's hint changes to match.

| Mode | Description in the menu | The chat field says |
|---|---|---|
| **Design** | Create/refine the look and flow without logic | Describe the app you want to build... |
| **Plan** | For planning complex tasks before building | What would you like to plan? |
| **Agent** | For everything, from design to functionality | Build something wild... |

![The mode menu (highlighted) open above the chat field: Design, Plan and Agent with a one-line description each, Agent checked, and under them the thinking-level slider on Instant, with a lock on Thinking and Deep Thinking. The mode chip below reads Agent · Instant.](/img/docs/ai/ai-modes-1.png)

The mode chip is disabled while Nowa AI is working. Wait for the request to finish, or [stop it](chat.md#stop-a-request) first.

A new project opens in **Design** mode, unless you picked another mode in the dashboard's **What do you want to build?** box, where **Design** carries a **Start here** badge. Any other project opens in the last mode you chose in it on this device, or in **Agent** if you never chose one.

## Design mode

Design mode is where a new app takes shape. It designs your screens, the way people move between them and your app's theme, using demo data, so you can see the whole app and settle how it looks before anything is wired up. It doesn't connect real data or a backend: it doesn't set up APIs or Supabase, and it doesn't use connectors.

An empty Design chat explains the idea: describe the app, and Nowa designs it screen by screen, then makes it work one feature at a time.

Once your screens are designed, you have two ways to go:

- **Keep refining.** Tell Nowa AI what to change in the chat, such as "Make the home screen feel lighter".
- **Make it work.** Switch to **Agent** and ask for one feature at a time, such as "Make the booking form save bookings". Nowa AI often suggests one under **Suggested next steps**, and a suggestion with the **Agent** badge switches the mode for you. See [Pick a suggested next step](chat.md#pick-a-suggested-next-step).

## Plan mode

Plan mode is the safe way to think through a big or unclear change. Nowa AI reads your project, asks you questions and writes a plan you can review, and nothing in your project changes until you say so. It can't edit your files or add and remove packages (ready-made add-ons for your app). With the Supabase connector on, it can look at your database to plan around your real tables, but it never changes them.

1. Switch to **Plan** and describe what you want, such as "Plan a Favorites feature for my recipe app".
2. If a **Questions** card appears, pick an answer for each question. Nowa moves on to the next question by itself. Choose **Other...** to type your own answer.
3. Click **Send Answers**. The button appears once every question has an answer.
4. Read the **Implementation Plan** card: a summary, the **Key Decisions** and the numbered steps. Click **Technical details**, when it's shown, to show or hide the technical notes for each step.
5. To change the plan, reply in the chat. Nowa AI rewrites the whole plan, so you always review one complete version.
6. Click **Implement this plan**. Nowa switches to Agent mode and sends "Implement this plan". Click **Keep planning** instead to hide the two buttons and keep refining.

Only the latest plan keeps its buttons, and they stay hidden while Nowa AI is working.

## Agent mode

Agent mode builds for real: screens, logic, data, packages, fonts, images and other files. Use it whenever something has to work, not only look right. It's also the only mode that can use the Figma connector and change your Supabase backend. See [Connect Figma and Supabase to Nowa AI](connectors.md).

On long requests it keeps a **Tasks** card with a progress bar, and each later update shows as one line with the task it finished, so you can see how far along it is. Each step it takes shows in the conversation. See [Chat with Nowa AI](chat.md).

## Set the thinking level

The slider under the modes, in the same menu, sets how much Nowa AI reasons before it acts. Drag it or click a level. Pointing at a level shows what it's for. More thinking helps with tricky work, and less gets small edits done faster.

| Level | Shown when you point at it | Good for |
|---|---|---|
| **Instant** | Fastest. Great for quick edits. | Small, clear changes. |
| **Thinking** | Balanced. Great for most tasks. | Most requests. This is the default. |
| **Deep Thinking** | Extra reasoning. Great for complex tasks. | Big features and tricky logic. It takes longer and uses more credits. |

The level applies to every mode, and switching modes keeps it. Nowa remembers your choice for the project, and uses it as the starting level for projects where you haven't chosen one. The dashboard's **What do you want to build?** box has the same menu.

**Thinking** and **Deep Thinking** are part of every paid plan. On the free plan, Nowa AI runs at **Instant**, and the other two levels show a lock with the tooltip **Needs a paid plan**. Picking one opens **Time to level up**, where **Upgrade** shows the plans. See [Plans, billing and AI usage](../account/plans-and-usage.md).

:::note
Looking for "Think Mode"? There's no separate toggle: the thinking level sets how much Nowa AI reasons, and you can read its thinking among the steps in the conversation.
:::

## When to use which

| You want to | Use |
|---|---|
| See the screens of a new app quickly, before logic exists | **Design**, then **Agent** |
| Change colors, spacing, text or layout | **Design** |
| Review a big or unclear task before anything changes | **Plan**, then **Implement this plan** |
| Add a feature, wire data, fix errors, add packages | **Agent** |
| Use Figma or Supabase | **Agent** |

:::tip
**Fix with AI** and **Explain with AI** on an error send their ready-made prompt in whichever mode is active. Plan mode never changes your project, so switch to **Agent** first if you want the fix applied.
:::

## Next steps

- [Write prompts that work](prompting.md)
- [Chat with Nowa AI](chat.md)
- [Give Nowa AI context](context.md)
