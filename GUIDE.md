# DznInk guide

DznInk is a desktop canvas where an AI agent builds designs while you watch. You describe a screen, the agent draws it, and you look, point, adjust and export. This guide covers installing it, asking for designs, connecting other agents through MCP, adding design skills, and everything else the app does.

Version 0.2.2.

- [Install](#install)
- [A first design](#a-first-design)
- [The window](#the-window)
- [The chat](#the-chat)
- [Pointing at parts and pasting pictures](#pointing-at-parts-and-pasting-pictures)
- [Design context: the file's colours, type and rules](#design-context-the-files-colours-type-and-rules)
- [Design skills](#design-skills)
- [Using DznInk from Claude Code or another agent (MCP)](#using-dznink-from-claude-code-or-another-agent-mcp)
- [Working on the canvas](#working-on-the-canvas)
- [Files, pages and export](#files-pages-and-export)
- [Settings](#settings)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Where things are kept](#where-things-are-kept)
- [When something goes wrong](#when-something-goes-wrong)

## Install

### What you need

- A Mac (Apple Silicon or Intel), Windows 10 or 11, or Linux.
- For the chat inside the app: [Claude Code](https://claude.com/product/claude-code) installed on the computer, and either an Anthropic API key or Claude Code signed in to your Claude account. DznInk has no account of its own.
- To work from Claude Code or another agent instead, nothing more: DznInk serves its tools to them (see [MCP](#using-dznink-from-claude-code-or-another-agent-mcp)).

### Mac

1. Download `DznInk-mac-arm64.dmg` (Apple Silicon, M1 and later) or `DznInk-mac-x64.dmg` (Intel) from the [releases page](https://github.com/mo-fouad/dznink/releases).
2. Open the `.dmg` and drag DznInk into Applications.
3. Open DznInk. This version is not yet signed with Apple, so the first time macOS says it cannot verify the app. Open **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**. It asks once.
4. When you first save an API key or use the chat, macOS may ask to let DznInk use **"DznInk Safe Storage"** in your keychain. Choose **Always Allow**. (Because the app is not signed, each new version asks once again.)

To update, download the new version and replace the app in Applications. Your files, settings and added skills stay.

### Windows

Run `DznInk-win-x64.exe`. Windows shows "Windows protected your PC" because the installer is not signed yet: choose **More info**, then **Run anyway**.

### Linux

Use the AppImage (`chmod +x`, then run it) or install the `.deb` on Debian and Ubuntu.

On Windows and Linux, shortcuts use Ctrl where this guide says ⌘, and the menu shows while Alt is held.

## A first design

1. Open DznInk. A **Welcome** tab offers **New file**, **Open…**, a few ideas to ask for, and your recent files. Choose **New file**.
2. Open **Settings** (the gear at the top right, or ⌘,). Under **AI → Claude**, paste an Anthropic API key (**Get a key in your browser** opens the page that makes one), or leave it empty to use the sign-in of the Claude Code on your computer.
3. Type in the bar at the bottom of the window, for example: *A sign-in screen for a yoga studio app, calm and light*. Press Return.
4. Watch the canvas. The agent first agrees a small style guide with you if the file has none (it asks for a primary colour and what the product is), then builds the screen, then checks it.
5. When it is done, a bar at the top offers **Before** and **After** (B switches), **Undo all** and **Keep**.
6. Save with ⌘S. Files are `.dzn`.

## The window

- **Top left**: your open files as tabs, and under them the open file's pages as tabs. The first entry on the page line, with the palette icon, is **Design context**.
- **Under that**: the layers button (the layer list, ⌘\).
- **Top right**: the edit panel (⌥⌘\) and Settings.
- **Bottom**: the chat bar, and the zoom control at the right.
- The window follows the system's light or dark look; Settings can force one.

## The chat

The bar at the bottom asks an agent to build or change the design. It runs through the Claude Code installed on your computer, with your API key or Claude Code's own sign-in. The agent can only use DznInk's tools: it cannot read your other files or run anything.

- **Ask**: type and press Return. Shift+Return makes a new line.
- **While it works** the bar shows the current step ("Building "02 Home" · step 3"). The view follows the screen it is changing; pan or zoom and it stays where you are, and a chip at the edge of the canvas takes you back. **Following** in the bar turns this on and off.
- **Stop** (the square in the send button) interrupts it. What it already built stays.
- **The conversation**: ⌥⌘A or the speech-bubble button opens it above the bar. It also opens when a request ends, since the answer may hold a question. The pencil button starts a new conversation.
- **Before and after**: after each request, the bar at the top of the canvas shows the design before and after (B switches). **Undo all** takes back everything that request did, **Keep** keeps it. Everything one request did is a single undo step (⌘Z).
- **One file each**: a request works on the file that was in view when you sent it, even if you switch tabs, and cannot touch another file. Each file keeps its own conversation. One request runs at a time across the app.
- **"This"**: what you select is what "this" means in your message ("make this darker"). For several things, or things on other screens and pages, attach them (next section).

Good requests name the screen and what matters: *Add a profile screen after Home, same style, with an avatar, stats and a settings list.* You can also name a skill: *Use the editorial skill for a landing page.*

## Pointing at parts and pasting pictures

A message can carry parts of the design and pictures, shown as chips above the text.

- **Attach a part**: select a layer or a screen. A faint **+ name** chip appears above the text; click it. Or press **⇧⌘A**, or right-click the layer and choose **Add to chat**. Attached parts stay when you select something else, so you can gather parts from different screens and pages. On the canvas they are outlined in blue with a paperclip.
- **Paste a picture**: copy a screenshot or image and press ⌘V in the chat's text field. It shows as a thumbnail chip. (Text on the clipboard still pastes as text.)
- **Remove** one with its ✕. Click a part's chip to go to it.
- **Limits**: 8 parts and 6 pictures per message; a picture may be up to 20 MB.
- **What the agent gets**: each part's name, screen and page, and a picture of it as it is now; each pasted picture as an image. With parts attached, they are what "this" and "it" mean.
- **After sending**, the chips move onto your message in the conversation as small tags. Click a part's tag to go to it.
- **Pictures are for looking at.** "Make the cards look like this screenshot" works: the agent rebuilds what it sees with layers. Placing the picture itself in the design is not supported yet.

Each file has its own row of attachments. A part that is deleted leaves the row.

## Design context: the file's colours, type and rules

Every file can hold a style guide that the agent follows: colours, text styles, spacing, corner radii, components, a short brief and rules. Open it with **⇧⌘\**, **View → Design Context**, or the palette entry at the start of the page line. It shows in place of the canvas; Esc or a page tab goes back.

- **Colours**: pick a **Primary** colour and DznInk works out its shades (`primary-50` to `primary-900`), the text colour that reads on it, and the background, surface, text, muted and border colours that go with it, in light and dark. Add a **Secondary** and an **Accent** the same way. Nothing is saved until **Use these colours**; **Undo pick** drops a pick.
- **How they share a screen**: the **60 · 30 · 10** bar sets which colours cover the biggest, middle and smallest share of a screen. The agent builds in those shares.
- **Type, spacing and radii**: the sizes the agent uses for what it builds next. Screens already drawn keep their own.
- **Components**: the file's components; click one to go to it.
- **Brief and rules**: the product, who it is for, the tone, and rules such as "Buttons are 48 high". Edit, reorder, add or delete them.
- **Show screens** opens a live preview of the colours being picked: a sample dashboard, or one of your own screens.
- **Select a token and ask**: selecting a colour or style puts it in the chat bar, so *make this warmer* changes that token.

If a file has screens but no guide, ask the agent to make one: it starts from what the screens already use.

## Design skills

Skills are written design know-how the agent reads before it builds. They make the results more deliberate: clearer hierarchy, better spacing, type and colour.

### Built in

DznInk ships with eight, always on:

| Skill | For |
|---|---|
| `craft` | Hierarchy, spacing, type and colour: read first for any screen |
| `mobile-app` | Phone screens |
| `dashboard` | Data-heavy screens |
| `landing-page` | Marketing pages |
| `forms` | Sign-in, sign-up, settings, checkout |
| `minimal`, `editorial`, `bold` | Three looks to ask for by name |

The agent picks them by itself. To ask for one, name it: *a pricing page in the bold style*, or *use the editorial skill*.

### Adding skills

Open **Settings → Skills**.

- **Add from link**: paste a GitHub link to a `SKILL.md` file, to its folder, or to a whole repository. For a repository, DznInk lists its skills; tick the ones you want. Each is then shown in full, with its name and description (you can change both), before you **Add** or **Skip** it.
- **Add from this Mac**: lists the skills Claude Code already has on this computer (`~/.claude/skills`, and the skills of installed plugins), with a search box. Pick one, read it, and add it.
- Only the skill's `SKILL.md` text is kept (up to 100 KB). Nothing in a skill runs: it is advice the agent reads, and it cannot change the agent's rules or give it other tools. Read what you add.
- Each added skill has a switch to turn it **off** and on, and a menu with **Show text**, **Refresh** (fetch it again from where it came from, and show what changed) and **Remove**.

To use an added skill, name it in the chat: *use the frontend-design skill for this landing page*. The agent also sees the list and may pick one by itself.

**Who sees which skills**: skills you add reach the app's own chat. Claude Code and other agents connected through MCP see the eight built-in ones (they have their own skills on your computer).

## Using DznInk from Claude Code or another agent (MCP)

DznInk runs an MCP server while it is open, so Claude Code (or any agent that speaks MCP) can build in it. You watch the work on the canvas as it happens.

### Connect Claude Code

Open **Settings → AI → Claude Code** and press **Connect**. That adds DznInk to the Claude Code on this computer. Then, in a terminal:

```sh
claude
> build a sign-in screen in DznInk
```

DznInk must be open while the agent works.

### Connect another agent

The button beside **Connect** copies the command, which has this shape:

```sh
claude mcp add --transport http dznink http://127.0.0.1:7620/mcp --header "Authorization: Bearer <token>"
```

For any other MCP client, use:

- **URL**: `http://127.0.0.1:7620/mcp` (streamable HTTP). If 7620 is taken, DznInk uses the next free port up to 7629; the copied command always has the right one.
- **Header**: `Authorization: Bearer <token>`. The token is made once per install and kept in `~/Library/Application Support/DznInk/mcp-token` on a Mac.

The server listens on this computer only.

### What an agent can do

| Tools | What they do |
|---|---|
| `list_files`, `open_file`, `new_file`, `save_file`, `close_file` | Open files (each in a tab). With several open, every call names its `file`. |
| `get_guide` | How to write design JSX. Agents read it first. |
| `get_design_context`, `set_design_context` | Read and set the file's style guide. |
| `get_skill` | Read a built-in design skill. |
| `build_screen`, `insert`, `update`, `delete`, `move` | Build and change the design. |
| `get_document`, `get_jsx`, `get_node`, `find`, `get_selection`, `select` | Read the design back; see and set what is selected. |
| `export_image` | A picture of a screen or layer, so the agent can check its work. |
| `list_pages`, `open_page`, `add_page`, `rename_page`, `delete_page` | Pages. |
| `undo`, `redo`, `set_variables`, `search_icons`, `list_fonts`, `zoom_to_fit` | The rest. |

Point an outside agent at something by selecting it in DznInk: `get_selection` tells it what you selected. A layer you **Lock from the agent** (right-click, or ⇧⌘L) cannot be changed by any agent.

## Working on the canvas

- **Pan**: scroll, or drag the empty canvas. Space-drag pans from anywhere.
- **Zoom**: pinch or ⌘-scroll; ⌘= and ⌘-; ⌘1 or ⇧1 fits everything; ⌘2, ⇧2 or F zooms to the selection; ⌘0 is actual size.
- **Select**: click. Double-click goes deeper; ⌘-click picks the deepest layer; Esc selects the parent; Enter the first child; Tab the next one. ⇧-click or ⇧-drag a box to select several screens.
- **Layers** (⌘\): the layer list. Search by name, double-click to rename, drag to move, the eye hides a layer and the lock keeps agents from changing it.
- **Edit panel** (⌥⌘\): position, size, layout (row, column, gap, padding, alignment), text, opacity, radius, colour, one stroke and one shadow. Enter applies a field, Esc puts it back, the arrow keys step by 1 (10 with Shift).
- **Move and resize**: drag a screen to move it, or the selection's corners and edges to resize it. Edges snap to other layers; hold ⌘ to drag freely, ⇧ to keep proportions, Esc to give up. Right-click the empty canvas for snapping and the pixel grid.
- **Right-click a layer** for: Ask about this, Add to chat, Copy as PNG, SVG or JSX, Rename, Duplicate, Hide, Lock from the agent, Export, Zoom, Make a component, Delete.
- **Rename a screen**: double-click its name above it.

## Files, pages and export

- **Files**: each open file is a tab. ⌘N opens a Welcome tab, ⌘O opens a file, ⌘W closes a tab (asking about unsaved changes), ⌘S and ⇧⌘S save. A tab an agent is working in shows a spinning mark.
- **File types**: DznInk saves `.dzn`, which holds pages. It also opens `.pen` files (one page), and **imports Figma `.fig` files** into a new `.dzn` (⌘O and pick the `.fig`).
- **Pages**: tabs on the second line. Click to open, double-click to rename, right-click to rename or delete, **+** to add. ⌥⌘↑ and ⌥⌘↓ go to the previous and next page.
- **Export**: ⇧⌘E, right-click → Export, or **Export as PNG** in the edit panel. Copy a layer as PNG (⇧⌘C), SVG (⌥⌘C) or JSX from the right-click menu.
- **If the app closes unexpectedly**, unsaved changes are copied aside every few seconds, and the next start offers to restore them.

## Settings

Open with the gear or ⌘,.

- **Appearance**: System, Light or Dark.
- **AI → Claude**: your Anthropic API key for the chat. It is encrypted with the system keychain, shown only by its last four characters, and sent only to Anthropic. Without a key, the chat uses Claude Code's own sign-in.
- **AI → Claude Code**: **Connect** adds DznInk to Claude Code; the button beside it copies the command for other agents.
- **Skills**: the built-in skills, and the ones you add (see [Design skills](#design-skills)).
- **About**: the version, **Check for updates** (it tells you when a new version is out and where to get it; it installs nothing), and **Support DznInk**.

## Keyboard shortcuts

| | Mac | Windows and Linux |
|---|---|---|
| Settings | ⌘, | Ctrl+, |
| New tab, open, close tab | ⌘N, ⌘O, ⌘W | Ctrl+N, Ctrl+O, Ctrl+W |
| Next and previous tab | ⌃Tab, ⌃⇧Tab (or ⇧⌘], ⇧⌘[) | Ctrl+Tab, Ctrl+Shift+Tab |
| Save, save as | ⌘S, ⇧⌘S | Ctrl+S, Ctrl+Shift+S |
| Undo, redo | ⌘Z, ⇧⌘Z | Ctrl+Z, Ctrl+Shift+Z |
| Export selection as PNG | ⇧⌘E | Ctrl+Shift+E |
| Copy as PNG, as SVG | ⇧⌘C, ⌥⌘C | Ctrl+Shift+C, Ctrl+Alt+C |
| Duplicate, hide, lock from the agent | ⌘D, ⇧⌘H, ⇧⌘L | Ctrl+D, Ctrl+Shift+H, Ctrl+Shift+L |
| Delete | ⌫ | Delete |
| Zoom in, out, fit, selection, actual size | ⌘=, ⌘-, ⌘1, ⌘2, ⌘0 | Ctrl+=, Ctrl+-, Ctrl+1, Ctrl+2, Ctrl+0 |
| Layers, Design context, edit panel | ⌘\, ⇧⌘\, ⌥⌘\ | Ctrl+\, Ctrl+Shift+\, Ctrl+Alt+\ |
| Conversation | ⌥⌘A | Ctrl+Alt+A |
| Add the selection to the chat | ⇧⌘A | Ctrl+Shift+A |
| Previous and next page | ⌥⌘↑, ⌥⌘↓ | Ctrl+Alt+Up, Ctrl+Alt+Down |
| Before and after an agent's changes | B | B |
| Zoom to selection | F | F |

## Where things are kept

On a Mac, in `~/Library/Application Support/DznInk/`:

- `mcp-token`: the token MCP clients need.
- `skills/`: the skills you added, as Markdown files.
- The API key, encrypted with the system keychain.
- Copies of unsaved changes, until you save.

Your designs are kept only in the files you save. DznInk sends nothing anywhere by itself: the chat talks to Anthropic through Claude Code, and the update check reads the latest version number from GitHub. The chat's conversations, including pictures you paste, are kept by Claude Code the way it keeps any conversation.

## When something goes wrong

- **"DznInk Safe Storage" asks for your password**: macOS is asking whether DznInk may use its own keychain entry. Choose **Always Allow**. It asks again after an update, because the app is not signed yet.
- **"Claude Code is not installed on this computer"**: install [Claude Code](https://claude.com/product/claude-code), then ask again. If it is installed somewhere unusual, start DznInk with `DZNINK_CLAUDE` set to its path.
- **"Claude Code is not signed in"**: add an API key in Settings, or run `claude` in a terminal once and sign in.
- **"Anthropic did not accept the API key"**: check the key in Settings and that its account has credit.
- **"This conversation holds too many images"**: start a new conversation (the button in the message, or the pencil above the conversation).
- **An agent cannot connect**: DznInk must be open. Press **Connect** again (or copy the command again), since the port may have changed if 7620 was taken.
- **A request seems stuck**: press Stop. What was built stays, and ⌘Z takes it back.

Problems and ideas: [Issues](https://github.com/mo-fouad/dznink/issues). Please say which system you are on and the version from Settings → About.
