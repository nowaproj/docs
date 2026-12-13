---
title: Connect your own AI agent
description: Let Claude, ChatGPT, Cursor, VS Code or another AI agent open your Nowa projects, see your board and build with Nowa's own tools while the board updates live.
sidebar_label: Connect your own agent
keywords: [external agent, connect external agent, Connect your AI agent, Nowa MCP, Local MCP, MCP server, Claude Code, Claude, Claude Desktop, ChatGPT, Codex, Cursor, VS Code, Copilot, Gemini CLI, Windsurf, Zed, bring your own agent, coding agent, MCP, mcp.json, add_image_assets, monorepo]
---

Already work with an AI agent? Connect Claude, ChatGPT, Cursor, VS Code or another agent to Nowa, and it can open your projects, see your board and build with Nowa's own tools. Your board updates while it works, so you can watch every change land and keep editing visually as you go.

## Before you start

- Sign in to Nowa, in the web app or the [desktop app](../get-started/desktop-app.md), with an account that can connect agents. It's open to a few accounts for now: to get access, email `team@nowa.dev` and the Nowa team will set you up.
- Use an agent that can add an MCP server by URL: Claude Code or the Claude app, Codex or ChatGPT, Cursor, VS Code with Copilot, or another one such as Gemini CLI, Windsurf or Zed. An MCP server is the standard connection point that lets an AI agent use another app's tools, and Nowa runs one for you.

Nowa has two servers for your agent. When your account has both, tabs at the top of the dialog switch between them:

- **Nowa MCP** works with all of these agents, wherever they run. Your agent signs in with your Nowa account and works on the project open in your Nowa window, in the web app or the desktop app.
- **Local MCP** runs inside the desktop app, for coding agents on the same computer, such as Claude Code, Codex and Cursor. Its URL holds a secret key instead of a sign-in, and stays the same, so you set up your agent once.

## Connect your agent

1. Open a project. Nowa starts a new chat in the **Assistant** panel; if you're already chatting, click **+** (**New chat**).
2. Click **Connect your AI agent** above the message field. The dialog shows the server's URL at the top, with a copy button.
3. On the left, pick who makes your agent: **Claude**, **ChatGPT**, **Cursor**, **VS Code** or **Other**, and follow its steps on the right. The table below sums them up.
4. Keep Nowa open while your agent works. The bottom of the dialog reads "Agents work on the project open in this window" once your window is connected, or says why it can't connect.
5. In your agent, ask it to list and open a Nowa project, then tell it what to build. For example: "List my Nowa projects and open Recipe Box. Then add a Favorites screen that shows saved recipes."

![The Connect your AI agent dialog in the web app: the Nowa MCP server URL (https://mcp.nowa.dev/mcp) with its copy button and "Agents sign in with your Nowa account. No API keys." Below, the agent list on the left (Claude, ChatGPT, Cursor, VS Code, Other; highlighted), with Claude picked, and on the right the Claude Code command with its copy button and the Claude app steps with Open Claude. At the bottom, "Agents work on the project open in this window" and, on a plan without a limit, Unlimited calls.](/img/docs/ai/ai-external-agent-1.png)

| Your app | What to do |
|---|---|
| Claude Code | Run the command in a terminal (such as Terminal on macOS) to add Nowa for every folder. Then run `/mcp` in Claude Code, pick **nowa** and sign in. |
| Claude app (desktop and web) | Click **Open Claude** to go to **Settings › Connectors**, choose **Add custom connector**, name it Nowa and paste the URL. Click **Connect** and sign in. |
| Codex | Run the command in a terminal and sign in. |
| ChatGPT (web and desktop) | Click **Open ChatGPT** to go to **Plugins** and choose **Add custom MCP server**. Name it Nowa, paste the URL and pick **OAuth**. Create it, sign in, then type **@Nowa** in a chat. |
| Cursor | Click **Add to Cursor** and confirm. Then click **Connect** beside Nowa in Cursor's **Settings › Tools & MCP** and sign in. |
| VS Code (Copilot agent mode) | Click **Install in VS Code**, confirm, and sign in when VS Code asks. |
| Other (any MCP client) | Add a remote MCP server over **HTTP** with the URL, and sign in when it asks. |

With **Local MCP**, only the coding agents have steps, and there's no sign-in: the key in the URL lets your agent in.

If **Add to Cursor** or **Install in VS Code** doesn't open the app ("The link didn't open"), install the app, or add the URL in its MCP settings, as in [Add Nowa to Cursor](#add-nowa-to-cursor).

Your agent may ask your permission before it uses a Nowa tool, as it does for any MCP server. Approve it to let your agent work.

The bottom of the dialog also shows how many calls your plan has left, such as "25 of 30 calls left today" (or **Unlimited calls**): click it to open **Usage**. When they run out, Nowa refuses your agent's calls until the period resets.

:::warning
The **Local MCP** URL holds a secret key to your projects. Keep it out of shared configs.
:::

### Add Nowa to Cursor

If the one-click link doesn't work, add Nowa by hand. Cursor reads MCP servers from a settings file: `~/.cursor/mcp.json` in your home folder for every project, or `.cursor/mcp.json` inside one project. Add Nowa under `mcpServers`, with the URL from the dialog:

```json
{
  "mcpServers": {
    "nowa": {
      "url": "<URL>"
    }
  }
}
```

If the file already lists other servers, add the `nowa` entry next to them. With **Nowa MCP**, then click **Connect** beside Nowa in **Settings › Tools & MCP** and sign in. A **Local MCP** URL holds your secret key, so prefer the file in your home folder when the project folder is shared, for example through Git. See [Cursor's MCP docs](https://cursor.com/docs/mcp).

## What your agent can do

Your agent gets Nowa's building rules when it connects, so its changes fit the visual editor. Agents show the name of each tool they call, so here's what each one does:

| Group | Tools | What your agent can do |
|---|---|---|
| Projects | `list_projects`, `open_project`, `current_project` | List your local and cloud projects (cloud projects need you signed in), open one in the Nowa window, and check which one is open. In a project with several packages, pick the package to edit. Switching saves the open project first. |
| Orientation | `get_project_overview`, `get_guidelines`, `get_theme` | Read your screens and components, the home screen, the theme, an outline of your code, your **Custom Instructions**, the problem counts, what is open and selected, and Nowa's building rules. |
| Board | `get_selection`, `get_widget_tree`, `open_in_canvas`, `screenshot`, `save_project`, `list_boards`, `get_board`, `place_on_board` | See what you selected, read the widget tree (what the **Outline** shows), show a screen or widget on your board, take a screenshot, and save. List your boards, see what's on one and place widgets on it. A screenshot also reports build errors, overflows (content that doesn't fit) and placeholders. Saving restarts the Nowa Run preview if it is running. |
| Setup | `set_permissions`, `add_image_assets` | Add or remove app permissions, the way **Permissions** in project settings does. Add images from links or files on your computer to your project's images, ready to use. PNG, JPG, GIF, WebP, BMP and SVG work, up to 20 images per call and 20 MB each. |
| Editing | `read_file_content`, `inspect`, `list_project_files`, `search_code`, `grep_files`, `write_top_level_code`, `write_class_member`, `remove_declaration`, `replace_expression`, `edit`, `write`, `move_file`, `analyze`, `read_logs`, `read_build_log`, `git`, `packages`, `set_up_languages`, `download_font`, `model_generation_instructions` | The same tools Nowa AI uses: read and search your code, create and change screens, components, models and functions, edit, move and rename other files, check problems, app logs and the log of a failed build, use Git, manage packages, set up your app's languages and add Google fonts. |

Give `add_image_assets` image links, such as the ones your agent gets from Figma's own MCP, and Nowa downloads the images for you.

Nowa's building rules also have your agent place each new screen or component on your board in a row of its own, with its states, such as Loading, Empty and Error, beside it. Previews and sample data go in a `design` folder, so your app ships only the real widgets.

<video controls playsInline preload="metadata" width="100%">
  <source src="/videos/whats-new/3.14.1-agent-board-rows.mp4" type="video/mp4" />
</video>

Some safeguards keep your app working:

- Code that Nowa can't read (it doesn't parse) is refused instead of saved.
- An edit can't land on the wrong widget if the design changed in the meantime.
- Your agent can edit your app's main iOS and Android settings files, but permissions go through `set_permissions`, and edits to Nowa's own project settings and to generated translation files are refused. Working in the code? See [What Nowa adds to your code](../code/generated-code.md#project-files).
- In a project with several packages, your agent edits the package open in Nowa. Before it changes a file outside it, like your developers' app, Nowa asks in **Edit a file outside &lt;package&gt;?**: **Allow** lets it change that file until you close the project, and **Cancel** leaves the file as it is. See [Work with a monorepo](../code/import.md#work-with-a-monorepo).
- Calls run one at a time. Opening a project gives up after 3 minutes.

Some parts of Nowa AI's chat aren't available to a connected agent: tasks, clarifying questions, suggested next steps, bug reports, saving chat attachments, and Nowa AI's web searches and API test calls.

## If the dialog says the server isn't running

With **Local MCP**, the full message is "The server is not running. Port 4680 may be in use; free it and restart Nowa." A port is a numbered connection point on your computer, and Nowa needs port 4680 for your agent. To fix it, close the program that uses port 4680, then restart Nowa.

## Next steps

- [Install the desktop app](../get-started/desktop-app.md)
- [Custom Instructions](prompting.md#custom-instructions): your connected agent receives them too
- [Connect Figma and Supabase to Nowa AI](connectors.md)
