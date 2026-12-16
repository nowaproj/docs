---
title: Workspaces and team members
description: Group cloud projects in a workspace, invite teammates as Owner, Editor or View Only to work on them together, manage who belongs to it, and switch to your team's organization.
sidebar_label: Workspaces
keywords: [workspace, organization, seats, admin, team, members, invite, invitation, roles, owner, editor, view only, collaboration, live collaboration, work together, share project, client access, leave workspace, delete workspace, move to workspace, Personal]
---

A workspace is a shared home for cloud projects. Put your team's projects in one, invite people by email, and decide who can change things and who can only look, for example a client who wants to follow your progress.

## How workspaces work

- **Personal** holds the projects that aren't in a workspace. Its menu entry says "Projects not in a workspace".
- A workspace holds cloud projects and its members. Local projects can't be in a workspace: they show only under **Personal**, in the desktop app.
- The dashboard shows one workspace at a time. Nowa remembers your choice on this device.
- Everyone in a workspace can work in the same project at the same time. See [Work on a project together](./work-together.md).
- Workspaces have no comments. The project menu also has no option to duplicate a project.

Every member has a role:

| Role | What it means |
|---|---|
| **Owner** | Manages the workspace. Only an owner sees the invite row, can rename or recolor the workspace, and can delete it. |
| **Editor** | The default role for people you invite. Editors work on the workspace's projects. |
| **View Only** | Can open projects but not change them. Good for clients and reviewers. See [Open a project as View Only](#view-only). |

## Create a workspace

1. In the dashboard sidebar, click the workspace switcher under the Nowa logo. It reads **Personal** until you pick another.
2. Click **Create workspace**.
3. Pick a color (Nowa picks one at random) and type a name in **Workspace Name**, such as your company's or your client's name.
4. Click **Create**. The new workspace opens on the dashboard.

If you leave the name empty, Nowa says "Name cannot be empty".

![The workspace switcher at the top of the dashboard sidebar with its menu open and highlighted: Personal (Projects not in a workspace, checked), a workspace named Docs capture with its gear icon, and Create workspace.](/img/docs/account/account-workspaces-1.png)

## Switch workspaces and move projects

Open the switcher and click **Personal** or a workspace. The **Projects** list then shows that workspace's cloud projects.

A project you create from **New project** or from the prompt box starts in **Personal**. To put a cloud project in a workspace, so its members can open it:

1. Click ⋮ on the project card, then **Move to workspace...**.
2. In the move dialog, pick **Personal** or a workspace.
3. Click **Move**. The dashboard switches to that workspace, so you can see the project in its new home.

**Clone from GitHub**, **Import project** and **Save your app** have a workspace chip, so you can choose the workspace as you create the project.

## Invite people

Only an owner sees the invite row.

1. Open the switcher and click the gear next to the workspace. **Workspace settings** opens.
2. Under **Members**, type your teammate's email address. The field shows "teammate@company.com" as a hint.
3. Pick a role: **Editor** (the default) or **View Only**.
4. Click **Invite**. Nowa emails an invitation, and the person appears in the list with a **Pending** badge until they accept.

To cancel or resend, click the **Pending** badge, then **Cancel invitation** or **Resend invitation**. If the address isn't valid, Nowa says "Please enter a valid email address".

![The Workspace settings dialog of a workspace you own: the Workspace name field with its color swatch; Members (1 person) with the invite row (the teammate@company.com hint, the Editor role menu and Invite) and the member list showing you as Owner (last name and email blurred), highlighted; and the red Delete workspace box (highlighted) above Cancel and Save changes. No invitation is pending in this example.](/img/docs/account/account-workspaces-2.png)

## Accept an invitation

Got an invitation? Here's how to join:

1. Open the link in the invitation email.
2. Sign in with the invited account if Nowa asks.
3. When you see "Invitation accepted!", click **Ok**. The workspace now appears in your switcher.

If the link names a different email than the account you're signed in with, Nowa signs you out and opens the sign-in page. Sign in with the invited email and Nowa returns you to the invitation. If the invitation can't be accepted, the page shows the error instead.

## Change roles or remove people

If you're an owner, click a member's role badge to open a menu:

- **Make Owner**, **Make Editor** or **Make View Only** changes their role (you see the roles they don't have yet).
- **Remove member** takes them out of the workspace after you confirm.

You can't invite someone as an owner. To add another owner, invite them as **Editor**, then choose **Make Owner** once they've joined. If you change your own role, Nowa warns that you will lose access to some settings and asks you to confirm.

## Rename, leave or delete a workspace

- **Rename or recolor:** change the name or the color swatch, then click **Save changes**. Only owners can.
- **Leave:** if you aren't an owner, click **Leave workspace**. You lose access to the workspace and its projects.
- **Delete:** if you're an owner, click **Delete workspace** and confirm.

:::warning
Deleting a workspace cuts off every member's access. Nowa asks you to confirm, and says its projects move to your **Personal** space.
:::

## Open a project as View Only {#view-only}

A **View Only** member can open and explore a project, but nothing they do changes it:

- The board toolbar shows **View only** instead of the tools. You can select widgets and right-click one to **Copy** it or **Export as image...**.
- The **Library** is read-only: you can browse and open what's in it, but not add, rename, move or delete anything.
- The save icon in the status bar is hidden, and the code editor is read-only.
- In code mode, right-clicking a file in the **Files** panel only offers **Copy as path**.
- **Project Details** hides the **Sharing** section.
- Other people in the project see you in the top bar, and you see their changes as they happen and can [follow them](./work-together.md#follow).

Ask an owner to change your role if you need to edit.

## Organizations {#organizations}

An organization puts a whole team on one plan, with shared workspaces, billing and AI credits. You only see it if you belong to one.

- **Pick it:** in the dashboard sidebar, choose your organization in the picker above your name, or **Personal** for your own account. While it's picked, the workspace switcher lists the organization's workspaces, open to everyone in it, and **Billing**, **Usage** and Nowa AI's credits are the organization's, even in your personal projects.
- **See who's in it:** **Settings** → **Organization** shows the **Seats** used, the **Members** with their roles (**Owner**, **Admin** or **Member**) and the **Workspaces**.
- **Invite people** (owners and admins): type an **Email address**, pick **Admin** or **Member**, and click **Invite**. They show as **Invited** until they accept with the link in their email. Next to each member, you can change their role, resend or cancel an invite, or remove them. Once every seat is taken, you can't invite anyone else.

## Next steps

- [Work on a project together](./work-together.md)
- [Create and manage projects](./projects.md)
- [Share your app](../test/share.md) with people who aren't members
- [Account settings](./account-settings.md)
