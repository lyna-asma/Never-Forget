# Never-Forget — Plain-English Project Guide

Welcome! If you're opening this project and thinking *"Okay, what actually is all this, how do the pieces fit together, and how do I use it?"* — this guide is for you.

Let's walk through **Never-Forget** in simple, everyday words.

---

## 1. What Is Never-Forget? (The Big Picture)

**Never-Forget** is a lightweight desktop widget app — basically sticky notes and floating pictures that live right on your desktop.

Instead of opening a browser tab or a heavy note app every time you want to check your to-dos, you get small, clean, customizable windows pinned straight onto your screen.

There are two kinds of widgets:
1. **Task / Note widgets** — Notes with regular text, bullet lists, and clickable checklists. You can customize their theme, font, font size, corner roundness, and pin them on top of other windows.
2. **Image widgets** — Floating pictures (even with transparent backgrounds!) that sit on your desktop like stickers or inspiration boards.

Two key ideas behind the app:
- **Offline-first:** Everything is saved straight to your computer right away. You never need internet to open, read, or edit your notes.
- **Optional Notion sync:** If you use Notion, you can link any Task/Note widget to a specific section on a Notion page so your desktop note and your Notion page stay in sync automatically.

---

## 2. The Tech Stack (What It's Built With)

One of the nicest things about this project is how clean and minimal the stack is. There is no complicated build pipeline or framework magic hiding behind the scenes.

| Piece | What It Is (In Simple Words) |
| :--- | :--- |
| **Electron (`^44.5.0`)** | A tool that lets you build real desktop apps using web languages (HTML, CSS, JS). Under the hood, it bundles a mini Chromium browser (for the screen UI) together with Node.js (for talking to your computer's files, windows, and system tray). |
| **HTML, CSS & Vanilla JavaScript** | No React, no TypeScript compiler, no Tailwind, no Webpack/Vite. Just plain CommonJS JavaScript (`require` / `module.exports`), normal HTML files, and standard CSS. When you edit a file and restart the app, it runs directly. |
| **Zero Runtime Dependencies** | Look at `package.json`: the only package installed is `electron` itself (under `devDependencies`). Even the Notion integration talks to Notion using Node/Electron's built-in `fetch` and `crypto` tools instead of extra third-party libraries. |
| **Local JSON Files** | Instead of setting up a database like SQLite or MongoDB, your notes and Notion settings are saved as simple, readable JSON files on your computer. |

---

## 3. How the Architecture Works (The 3-Layer Electron Model)

If you're new to Electron, the most important thing to understand is that **an Electron app is split into two worlds, connected by a security guard**.

Think of it like a restaurant:

1. **The Renderer (`src/renderer/`) — The Dining Room (What You See)**
   - Every floating widget is its own little browser window loading `index.html`, and the management dashboard is a window loading `manager.html`.
   - Just like a normal webpage, the Renderer knows how to draw buttons, text, colors, scrollbars, and animations.
   - **Important rule:** For safety, the Renderer is locked down (`nodeIntegration: false`, `contextIsolation: true`). It is **not** allowed to touch your hard drive, read files, or control OS windows directly.

2. **The Preload Script (`src/preload/preload.js`) — The Waiter / Security Bridge**
   - Because the Renderer can't talk to the OS directly, the Preload script sits in between and hands it a small, approved menu of actions called `window.widgetAPI` (plus `window.widgetAPI.notion`).
   - Behind the scenes, it uses Electron **IPC** (*Inter-Process Communication* — basically sending messages back and forth between the window and the app's brain).

3. **The Main Process (`src/main/`) — The Kitchen / Brain**
   - This runs in Node.js with full access to your computer.
   - It starts the app, makes sure you don't accidentally launch two copies at once, creates and positions all widget windows, builds right-click menus and the system tray icon, saves/loads JSON files on disk, and runs Notion sync in the background.

Here is how those three layers talk to each other:

```text
+-------------------------------------------------------------------+
|  1. RENDERER (index.html / manager.html + CSS + JS)               |
|     "What you see and click on screen"                            |
|     Example: You type a task, drag a widget, or click Sync Now    |
+---------------------------------+---------------------------------+
                                  |
                                  | calls window.widgetAPI.*
                                  v
+---------------------------------+---------------------------------+
|  2. PRELOAD (src/preload/preload.js)                              |
|     "The security guard / approved bridge"                        |
|     Exposes safe functions via contextBridge & Electron IPC       |
+---------------------------------+---------------------------------+
                                  |
                                  | sends IPC messages
                                  v
+---------------------------------+---------------------------------+
|  3. MAIN PROCESS (src/main/ + src/notion/)                        |
|     "The brain running in Node.js"                                |
|     - Moves/creates/resizes Electron BrowserWindows               |
|     - Saves widgets.json & notion-config.json to disk             |
|     - Calls Notion's HTTPS API in the background                  |
+-------------------------------------------------------------------+
```

### Two Quick Real-Life Examples

- **When you drag a widget across your desktop:**
  1. The Renderer (`renderer.js`) notices your mouse press and movement (as long as you're not clicking a button, editing text, or dragging the scrollbar).
  2. It calls `window.widgetAPI.startWindowDrag(...)` and `window.widgetAPI.dragWindowTo(...)`.
  3. Preload forwards those coordinates to `main.js`, which moves the actual Electron window on your screen and saves the new `x, y` position to disk when you let go.

- **When you edit a note and stop typing:**
  1. As you type, `renderer.js` updates the blocks and waits 2 seconds after you pause (or saves immediately if you exit Edit mode).
  2. It calls `window.widgetAPI.saveWidgetContent({ title, blocks })`.
  3. `main.js` saves everything to `widgets.json`, refreshes the Manager window if it's open, and—if the widget is linked to Notion—quietly schedules a background sync to Notion.

---

## 4. Folder & File Tour (Where Everything Lives)

Here is what each file in the repository actually does:

### Main Process (`src/main/`)
- **`main.js`** — The heart of the app. Handles single-instance locking, creating widget windows, keeping windows inside visible monitor bounds (`getSafeWindowPosition`), window dragging, right-click context menus, the system tray icon, the Manager window, all IPC listeners, and the automatic Notion polling timer.
- **`storage.js`** — Loads and saves `widgets.json`. Also cleans up ("normalizes") widget data on load, migrates older widget formats into the current structure, and converts old `file://` image paths into self-contained base64 images.
- **`widgetTypes.js`** — Keeps the widget type names (`"task"` and `"image"`) in one place so the codebase doesn't repeat raw strings everywhere.
- **`widgetFactory.js`** — Creates brand-new Task or Image widgets with default positions, sizes, and styles, and cleanly clones existing widgets when you click **Duplicate**.

### Preload Bridge (`src/preload/`)
- **`preload.js`** — Uses `contextBridge.exposeInMainWorld("widgetAPI", ...)` to expose only the specific IPC functions the widget UI and Manager UI are allowed to call.

### Renderer UI (`src/renderer/`)
- **`index.html`**, **`style.css`**, **`renderer.js`** — The floating widget window itself. Handles rendering text/bullet/checkbox blocks, rendering images (including drag-and-drop image files), Edit mode, Markdown typing shortcuts, 9 visual themes, 4 font styles, pointer-based window dragging, and the custom theme-matched scrollbar.
- **`manager.html`**, **`manager.css`**, **`manager.js`** — The **"Never-Forget — Manage Widgets & Notion"** dashboard window. Lets you create/open/delete widgets, customize themes/fonts/sizes/corners/image fit, enter your Notion token, and link widgets to Notion pages.

### Notion Integration (`src/notion/`)
- **`notionClient.js`** — Sends raw HTTPS requests to Notion's API (`https://api.notion.com/v1`, version `2022-06-28`) using built-in `fetch`. Handles token verification, finding pages, extracting page IDs from pasted Notion URLs, finding Callout/Toggle regions on a page, and reading/updating/creating/deleting blocks.
- **`notionMapper.js`** — Translates back and forth between Never-Forget blocks (`text`, `bullet`, `checkbox`) and Notion blocks (`paragraph`, `bulleted_list_item`, `to_do`, headings, numbered lists), while safely preserving unsupported Notion blocks without breaking them.
- **`notionSync.js`** — The two-way sync brain. Handles connecting a widget to a Notion region, pushing only changed blocks (differential sync), pulling updates from Notion using SHA-256 content hashes to detect changes, and preventing overlapping syncs with a per-widget lock.
- **`notionStorage.js`** — Saves and loads your Notion Integration Token and workspace info in a separate `notion-config.json` file.

### Other Folders & Root Files
- **`assets/`** — Holds app assets like `icon.png` for the system tray.
- **`docs/`** — Project documentation (`architecture.md`, `plan.md`, and this `project-guide.md`).
- **`package.json`** — Defines the project metadata, `"start"` / `"dev"` scripts (`electron .`), and the `electron` dev dependency.

---

## 5. How Saving Data Works

Your data is stored inside your operating system's standard app-data folder (`app.getPath("userData")`) under the `never-forget` folder—for example, `%APPDATA%\never-forget\` on Windows.

Inside that folder, the app keeps two separate files:
1. **`widgets.json`** — Stores every widget's ID, type (`task` or `image`), screen position, window size, `alwaysOnTop` setting, visual style, content (title + blocks, or image source), and optional Notion link metadata.
2. **`notion-config.json`** — Stores your Notion Integration Token, bot name, workspace name, and connection state separately from your widget data.

**Why saving doesn't easily corrupt your notes:**
Both `storage.js` and `notionStorage.js` use **atomic writes**: they write the new JSON to a `.tmp` file first (`widgets.json.tmp`) and then rename it over the real file. That way, even if your computer crashes mid-save, your notes file doesn't end up half-written.

**How images are stored:**
When you drop or pick a picture for an Image widget, it's saved inside the widget as a **base64 data URL** (`data:image/...;base64,...`). In simple terms, the image bytes are turned into text right inside `widgets.json`, so your widget keeps showing the picture even if you later move or delete the original image file from your Desktop or Downloads folder.

---

## 6. How Notion Sync Works (In Simple Words)

Notion sync is built to be **safe, polite, and non-destructive**:

- **Scoped to one region:** Instead of taking over an entire Notion page, each linked widget connects to **one specific Callout or Toggle block** (a "region") on that page. Everything else on your Notion page is left completely untouched.
- **Smart differential push (Local → Notion):**
  - While you're typing, the app waits **2 seconds** after you pause before pushing to Notion (or **300ms** as soon as you exit Edit mode).
  - Instead of wiping and rewriting the whole list every time, `notionSync.js` checks a short SHA-256 hash of your blocks and only updates changed text/checkboxes, appends new items, or removes deleted items.
- **Automatic background pull (Notion → Local):**
  - Never-Forget checks Notion **3 seconds after startup** and then **every 60 seconds** in the background, so edits you make on your phone or in the Notion web app show up on your desktop.
  - If you are currently actively editing a widget (or waiting for a local edit to finish pushing), the background pull skips that widget so it never overwrites what you're typing.
- **Safe to disconnect or delete:** Deleting a widget locally or clicking **Unlink** never deletes your notes in Notion. And if you duplicate a Notion-linked widget, the copy starts disconnected so two widgets don't fight over the same Notion block.

---

## 7. How to Run & Use Never-Forget

### Running the App

Make sure you have **Node.js** installed, then open a terminal in the project folder:

```powershell
# First time only: install Electron
npm install

# Start Never-Forget
npm start
```

(`npm run dev` runs the exact same `electron .` command.)

---

### Everyday Controls

- **Create widgets:** Right-click any widget → **Add Widget** → **Task / List** or **Image**, or use the System Tray / Manager window.
- **Move & resize:**
  - Drag the header (or anywhere on a widget when you aren't in Edit mode) to move it.
  - Drag any edge or corner of a widget to resize it.
  - For long notes, scroll with your mouse wheel or by dragging the scrollbar on the right.
- **Edit a Task / Note widget:**
  - Right-click the widget → **Edit** (or double-click the header to open the menu). A blue **Editing** badge appears in the top-right.
  - Click the title or any line to type.
  - To finish editing and save, press **`Escape`**, press **`Ctrl + Enter`**, or simply click outside the widget.
- **Check off tasks anytime:** You can click checkboxes to mark them done **without** entering Edit mode.

#### Quick Typing Shortcuts (Markdown)
While in Edit mode, typing these at the start of a regular text line converts it automatically:

| Type This | What It Becomes |
| :--- | :--- |
| `- ` or `* ` | Bullet point |
| `[] ` or `[ ] ` | Unchecked checkbox |
| `[x] ` or `[X] ` | Checked checkbox |

- **`Enter`**: Creates a new line of the same type below (or turns an empty bullet/checkbox back into plain text).
- **`Backspace`** at the very beginning of a bullet or checkbox: Turns it back into regular text.
- **`Backspace`** on a completely empty line (when there's more than one block): Deletes that line and moves your cursor up.

#### Customizing the Look
Right-click a widget (or open **Manage Widgets...**) to customize:
- **9 Themes** (for Task widgets): Demon Slayer, Valorant Protocol, Classic Yellow, Pastel Sky Blue, Mint Sage Green, Lavender Dream, Rose Peach, Dark Obsidian, and Clean White.
- **4 Font Styles**: Modern Sans, Tactical Gamer, Handwritten Note, and Monospace Code.
- **4 Font Sizes**: Small (`13px`), Normal (`15px`), Large (`18px`), and Extra Large (`22px`).
- **Corner Radius**: Sharp (`0px`), `8px`, `16px`, `24px`, Round/Pill (plus `36px` for Image widgets).
- **Always on top**: Keeps that widget floating above all other apps.
- **Duplicate / Delete**: Quickly clone a widget or remove it.

#### Using Image Widgets
- Click the empty placeholder box (or drag and drop an image file onto it) to pick a picture (`.png`, `.jpg`, `.jpeg`, `.svg`, `.webp`, `.gif`).
- Double-click an existing image (or right-click → **Change Picture...**) to swap it.
- Right-click → **Image Sizing** lets you switch between **Fill Widget (Cover)** and **Fit Inside (Contain)**, and **Corner Radius** → **Round / Circle** turns square widgets into circles.

#### System Tray & Manager Window
- Closing a widget or the Manager window does **not** quit the app — Never-Forget stays alive quietly in your **System Tray** (near your clock).
- **Left-click** the tray icon to open **Manage Widgets & Notion...**.
- **Right-click** the tray icon to add new widgets, **Show All Widgets**, or **Quit Never-Forget**.

---

### How to Connect Notion (Step-by-Step)

1. **Create a Notion Integration:**
   - Go to Notion's integrations page (`https://www.notion.so/my-integrations`), create a new **Internal Integration**, and copy its **Internal Integration Secret** (token).
2. **Share a Notion Page with Your Integration:**
   - Open the Notion page you want to sync in Notion, click **`...`** (top-right) → **Connections** → connect your integration. *(Notion only lets the app see pages you explicitly share with it.)*
3. **Connect in Never-Forget:**
   - Open **Manage Widgets & Notion** (from the tray icon or a widget's right-click menu).
   - Paste your token into the **Notion Workspace** panel and click **Connect**.
4. **Link a Widget to a Region:**
   - On any Task widget card in the Manager, click **+ Link Notion**.
   - Pick a shared page from the dropdown (or paste a Notion page URL/ID and click **Find**).
   - Pick an existing Callout/Toggle region on that page, or leave **"+ Create a new region on this page"** selected to let Never-Forget create a fresh `📌` Callout region for you.
   - Click **Connect & Sync**. A `☁️` icon will appear in the widget's header—you can click that `☁️` anytime to jump straight back to the Manager!
