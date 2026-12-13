---
title: Connect your own AI agent
description: Connect Claude, ChatGPT, Cursor, VS Code or another agent to Nowa with Nowa MCP, on the web or in the desktop app, and let it design and build your app while your board updates live.
sidebar_label: Connect your own agent
keywords: [Nowa MCP, MCP server, mcp.nowa.dev, Connect your AI agent, external agent, connect external agent, bring your own agent, Claude Code, Claude, Claude Desktop, ChatGPT, Codex, Cursor, VS Code, Copilot, Gemini CLI, Windsurf, Zed, coding agent, MCP, Local MCP, add_image_assets, monorepo]
---

Already work with Claude, ChatGPT, Cursor or VS Code? Connect it to Nowa with Nowa MCP, and it can open your projects, see your board and build with Nowa's own tools. Your board updates while it works, so you can watch every change land and keep editing visually as you go.

Nowa MCP works in the web version of Nowa and in the desktop app, on every plan. MCP (Model Context Protocol) is the standard way AI agents connect to other apps: you give your agent one link, `https://mcp.nowa.dev/mcp`, and sign in with your Nowa account. There are no API keys to copy or keep safe.

## Before you start

- A Nowa account. If you signed up with Apple, set a password first with **Forgot Password?** on Nowa's sign-in page, because your agent signs in with your email and password, or with Google.
- An agent that can add a remote MCP server: Claude Code, the Claude app (desktop and web), ChatGPT (web and desktop), Codex, Cursor, VS Code with Copilot, or another MCP client such as Gemini CLI, Windsurf or Zed.
- Nowa open, in your browser or in the desktop app, signed in with the same account your agent uses. Your agent builds in the project open in that window.

## Connect your agent

1. Open a project in Nowa.
2. In the **Assistant** panel, click **Connect your AI agent** above the chat field. The button shows in an empty chat: if your chat already has messages, click **+** (**New chat**) at the top of the panel first.
   ![The bottom of the Assistant panel in an empty chat: the highlighted Connect your AI agent button above the chat field.](/img/docs/ai/ai-external-agent-1.png)
3. In the **Connect your AI agent** dialog, click the copy button next to `https://mcp.nowa.dev/mcp`. It shows **Copied**.
4. On the left, pick your agent: **Claude**, **ChatGPT**, **Cursor**, **VS Code** or **Other**. Its steps show on the right. Follow them, as described in [Steps for each agent](#steps-for-each-agent).
5. When your agent opens **Sign in to Nowa** in your browser, enter your Nowa email and password and click **Allow access**, or click **Continue with Google**.
6. In your agent, ask it to open a Nowa project and tell it what to build. For example: "Open my Recipe Box app in Nowa and add a Favorites screen that shows saved recipes." The project opens in your Nowa window, and each new screen lands on your board.

![The Connect your AI agent dialog: the Nowa MCP URL https://mcp.nowa.dev/mcp with its copy button, the list of agents (Claude, ChatGPT, Cursor, VS Code and Other) and the Claude Code and Claude app steps for the selected agent, all three highlighted.](/img/docs/ai/ai-external-agent-2.png)

Your agent may ask your permission before it uses a Nowa tool, as it does for any MCP server. Approve it to let your agent work. You only set up your agent once: next time, ask it to open a project.

### Steps for each agent

| Agent | What to do |
|---|---|
| **Claude Code** | Run the command from the dialog in a terminal, the command-line app on your computer (such as Terminal on macOS). Then, in Claude Code, run `/mcp`, pick **nowa** and sign in. |
| **Claude app** (desktop and web) | Click **Open Claude** to open **Settings › Connectors**. Choose **Add custom connector**, name it Nowa and paste the URL. Click **Connect** and sign in. |
| **Codex** (CLI, IDE extension and app) | Pick **ChatGPT** in the dialog. Run its command in a terminal and sign in. |
| **ChatGPT** (web and desktop) | Pick **ChatGPT** in the dialog and click **Open ChatGPT** to open **Plugins**. Choose **Add custom MCP server**, name it Nowa, paste the URL and pick **OAuth**. Create it, sign in, then type **@Nowa** in a chat. |
| **Cursor** | Click **Add to Cursor** and confirm in Cursor. Then, in Cursor's **Settings › Tools & MCP**, click **Connect** beside Nowa and sign in. |
| **VS Code** (Copilot agent mode) | Click **Install in VS Code** and confirm in VS Code. Sign in when VS Code asks. |
| **Other** (Gemini CLI, Windsurf, Zed and more) | Add a remote MCP server over **HTTP** with the URL, and sign in when it asks. |

The Claude Code command adds a server named `nowa` for every folder you start Claude Code from:

```bash
claude mcp add --transport http --scope user nowa https://mcp.nowa.dev/mcp
```

The Codex command adds the server and signs you in:

```bash
codex mcp add nowa --url https://mcp.nowa.dev/mcp && codex mcp login nowa
```

If **Add to Cursor** or **Install in VS Code** doesn't open the app, the dialog says "The link didn't open. Install the app, or add the URL in its MCP settings." Install the app, or add `https://mcp.nowa.dev/mcp` in its MCP settings yourself, as in [Add Nowa to Cursor by hand](#add-nowa-to-cursor).

### Add Nowa to Cursor by hand {#add-nowa-to-cursor}

Cursor reads MCP servers from a settings file: `~/.cursor/mcp.json` in your home folder for every project, or `.cursor/mcp.json` inside one project. Add Nowa under `mcpServers`:

```json
{
  "mcpServers": {
    "nowa": {
      "url": "https://mcp.nowa.dev/mcp"
    }
  }
}
```

If the file already lists other servers, add the `nowa` entry next to them. Then click **Connect** beside Nowa in Cursor's **Settings › Tools & MCP** and sign in. See [Cursor's MCP docs](https://cursor.com/docs/mcp).

## Where your agent works

Your agent works through your Nowa window, so keep Nowa open while it works, signed in with the same account. The bottom of the **Connect your AI agent** dialog shows whether this window is ready:

- "Agents work on the project open in this window": your agent can work here.
- "Connecting this window…": Nowa is still connecting. Wait a moment.
- "This window can't connect: Sign in to Nowa again.": your agent can't reach this window. See [If your agent can't reach Nowa](#if-your-agent-cant-reach-nowa).

A few things to know:

- **Cloud and local projects.** Your agent works on your cloud projects from the web version or the desktop app, and on your local projects from the desktop app.
- **Several Nowa windows.** When your agent opens a project, it uses a window that already shows it. After that, it keeps working in the window showing the project it opened last. Otherwise, it uses the Nowa window you used most recently.
- **Nowa closed.** Your agent can still list your projects and read the files of your cloud projects. For anything else, it asks you to open Nowa, signed in with the same account, and carries on once you do, with no need to connect again.

## Calls and your plan

Every plan includes Nowa MCP calls each day, the free Starter plan too: 40 calls a day on Starter, 400 on Launch and 1,000 on Scale. Each tool your agent uses counts as one call. A call that couldn't run, like one made while Nowa is closed, doesn't count.

The bottom of the dialog shows how many calls you have left, such as "25 of 40 calls left today". Click it to open **Usage**. When your calls run out, Nowa refuses your agent's calls until they reset, and your agent tells you when that is. A higher plan includes more calls. For more about your plan, see [Plans, billing and AI usage](../account/plans-and-usage.md).

## What your agent can do

Your agent gets Nowa's building rules when it connects, so its changes fit the visual editor. Agents show the name of each tool they call, so here's what each one does:

| Group | Tools | What your agent can do |
|---|---|---|
| Projects | `list_projects`, `get_project`, `open_project`, `current_project` | List your cloud projects, and your local projects while the desktop app is open. See a project's details, open one in your Nowa window, and check which one is open. In a project with several packages, pick the package to edit. Switching saves the open project first. |
| Files without Nowa open | `read_project_file`, `list_project_folder` | Read a file and list a folder of a cloud project, even when Nowa is closed. When your window shows the project, they read it there, unsaved changes included. |
| Orientation | `get_project_overview`, `get_guidelines`, `get_theme` | Read your screens and components, the home screen, the theme, an outline of your code, your **Custom Instructions**, the problem counts, what is open and selected, and Nowa's building rules. |
| Board | `get_selection`, `get_widget_tree`, `open_in_canvas`, `screenshot`, `save_project`, `list_boards`, `get_board`, `place_on_board` | See what you selected, read the widget tree (what the **Outline** shows), show a screen or widget on your board, take a screenshot, and save. List your boards, see what's on one and place widgets on it. A screenshot also reports build errors, overflows (content that doesn't fit) and placeholders. Saving restarts the Nowa Run preview if it is running. |
| Setup | `set_permissions`, `add_image_assets` | Add or remove app permissions, the way **Permissions** in project settings does. Add images from links or files to your project's images, ready to use. PNG, JPG, GIF, WebP, BMP and SVG work, up to 20 images per call and 20 MB each. |
| Editing | `read_file_content`, `inspect`, `list_project_files`, `search_code`, `grep_files`, `write_top_level_code`, `write_class_member`, `remove_declaration`, `replace_expression`, `edit`, `write`, `move_file`, `analyze`, `read_logs`, `read_build_log`, `git`, `packages`, `set_up_languages`, `download_font`, `model_generation_instructions` | The same tools Nowa AI uses: read and search your code, create and change screens, components, models and functions, edit, move and rename other files, check problems, app logs and the log of a failed build, use Git, manage packages, set up your app's languages and add Google fonts. |

Give `add_image_assets` image links, such as the ones your agent gets from Figma's own MCP, and Nowa downloads the images for you.

Nowa's building rules also have your agent place each new screen or component on your board in a row of its own, with its states, such as Loading, Empty and Error, beside it. Previews and sample data go in a `design` folder, so your app ships only the real widgets.

In this video, one prompt in Claude Code adds a heart button to the drink tile, a component, so every screen that uses it changes right away. Then the new Favorites screen lands on the board with its Full and Empty states beside it.

<video controls playsInline preload="metadata" width="100%" poster="/videos/whats-new/3.18.1-nowa-mcp.jpg">
  <source src="/videos/whats-new/3.18.1-nowa-mcp.mp4" type="video/mp4" />
</video>

Some safeguards keep your app working:

- Code that Nowa can't read (it doesn't parse) is refused instead of saved.
- An edit can't land on the wrong widget if the design changed in the meantime.
- Your agent can edit your app's main iOS and Android settings files, but permissions go through `set_permissions`, and edits to Nowa's own project settings and to generated translation files are refused. Working in the code? See [What Nowa adds to your code](../code/generated-code.md#project-files).
- In a project with several packages, your agent edits the package open in Nowa. Before it changes a file outside it, like your developers' app, Nowa asks in **Edit a file outside &lt;package&gt;?**: **Allow** lets it change that file until you close the project, and **Cancel** leaves the file as it is. See [Work with a monorepo](../code/import.md#work-with-a-monorepo).
- Calls run one at a time. Opening a project gives up after 3 minutes.

Some parts of Nowa AI's chat aren't available to a connected agent: tasks, clarifying questions, suggested next steps, bug reports, saving chat attachments, and Nowa AI's web searches and API test calls.

## If your agent can't reach Nowa

- **Your agent asks you to open Nowa.** Open Nowa in your browser or the desktop app, signed in with the same account your agent signed in with, and open your project. A window signed in to another account is the usual reason. Your agent carries on once Nowa is open.
- **The dialog says "This window can't connect: Sign in to Nowa again."** Nowa couldn't check this window's sign-in, for example because it expired. Sign out of Nowa, sign in again, and open your project.
- **Your agent says your Nowa MCP calls are used up.** Wait until they reset, or move to a higher plan. See [Calls and your plan](#calls-and-your-plan).
- **Sign-in fails for an Apple account.** Accounts made with Apple have no password until you set one. Use **Forgot Password?** on Nowa's sign-in page, then sign in from your agent with your email and the new password.

## Local MCP (desktop app)

Some accounts also have Local MCP, a server that the desktop app runs on your own computer. In the desktop app, these accounts see **Nowa MCP** and **Local MCP** tabs at the top of the dialog. Local MCP has its own URL and commands, and your agent has to run on the same computer. Only the coding agents have steps there (Claude Code, Codex, Cursor, VS Code and other MCP clients), and there's no sign-in, because the URL holds a key to your projects. Keep that URL out of shared configs, such as a project folder you share through Git.

If the dialog says "The server is not running. Port 4680 may be in use; free it and restart Nowa.", another program is using port 4680, the numbered connection point Nowa needs on your computer. Close that program, then restart Nowa.

## Next steps

- [Custom Instructions](prompting.md#custom-instructions): your connected agent receives them too
- [Connect Figma and Supabase to Nowa AI](connectors.md)
- [Plans, billing and AI usage](../account/plans-and-usage.md)
