---
title: Work on a project together
description: Open the same cloud project as your teammates and build it together, seeing who's there and every change as it happens.
sidebar_label: Work together
keywords: [live collaboration, collaborate, work together, real time, co-editing, teammates, follow, avatars, saved first, cursor, pointer]
---

When you and your teammates open the same cloud project, from the web app or the desktop app, you work on it together and see each other's changes as they happen. There's nothing to turn on.

<Badge type="cloud" />

:::note
Live Collaboration works on cloud projects only for now, and we're bringing it to local projects soon.
:::

<video controls playsInline preload="metadata" width="100%" poster="/videos/whats-new/3.19-live-collaboration.jpg">
  <source src="/videos/whats-new/3.19-live-collaboration.mp4" type="video/mp4" />
</video>

## Who can join

Everyone in the workspace the project is in can work in it with you. To bring your team in, [invite them to a workspace](./workspaces.md#invite-people) and [move the project into it](./workspaces.md#switch-workspaces-and-move-projects). A project in **Personal** is only yours, but you can still open it in two windows, and each one shows up in the other like another person.

**View Only** members join too. They show up like everyone else, see every change and can follow others, but they can't change anything.

Everyone needs Nowa 3.19 or later. The web app is always up to date, and in the desktop app, install the update when Nowa offers it.

## See who's here

The other people in the project show up as avatars at the right of the top bar, each with their initials and ringed in their color. You see up to three, then **+N**, and you can point at **+N** to see the other names.

When someone is on the same board as you, you also see their pointer with their name, and an outline in their color around what they've selected. They see yours the same way.

## See changes as they happen

What someone types and drags on the board changes on yours while they do it, and edits they make in code mode show up when they save. Your own selection stays where it is when someone else saves, so you can keep working.

## Saving at the same time

When two people save the same file at once, Nowa keeps both changes if they touch different parts of it. When they can't both stay, like two edits to the same line or two screens moved on the same board, the first save wins, and the other person sees whose it was: "Lina saved home_page.dart first, so your unsaved change to it was replaced with theirs."

That's why it's best to keep **Auto save** on while you work together (click the save icon in the status bar to check). With someone else in the project, it saves each change right after you make it. Other people's saves to a file you've changed wait until you save yours, so the longer you wait, the more likely your change is to be replaced.

## Follow someone {#follow}

Click a person's avatar (**Follow Lina**) and your board shows what theirs shows. It moves with them from board to board, framed in their color with **Following** and their name at the top. To stop, click the avatar again (**Stop following Lina**), click or scroll your board, or open another file.

![Sam's window while following Lina Haddad: the board is framed in Lina's color with Following Lina Haddad at the top, and Lina's LH avatar in the top bar has a heavier ring (highlighted). On the board, Lina's named pointer and selection outline around the What are you craving today? headline on the coffee shop home screen.](/img/docs/account/account-work-together-1.png)

## Git and project settings

Everyone in the project shares its Git, so one person's commit, pull or branch switch is everyone's, and the **Git** panel updates for all of you. When a pull or a branch switch changes a lot of files, or someone changes the project's settings, Nowa reloads the project for everyone else ("The project changed, reloading it"), unless they have unsaved changes. See [Use Git](../code/git.md).

## If your connection drops

Nowa reconnects by itself and catches up on what changed while you were away, without reloading the project.

## Next steps

- [Workspaces and team members](./workspaces.md): invite people and pick their roles.
- [Use Git](../code/git.md): commit, sync with GitHub and work in branches.
- [Share your app](../test/share.md) with people who aren't members.
