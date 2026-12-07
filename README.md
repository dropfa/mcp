<p align="center">
  <img src="assets/logo.png" width="96" alt="DROP">
</p>

<h1 align="center">DROP MCP server</h1>

<p align="center">
  Give ChatGPT, Claude, Cursor and any other AI app your DROP files.<br>
  <a href="https://letsdrop.net/mcp">letsdrop.net/mcp</a> · <code>https://mcp.letsdrop.net/mcp</code>
</p>

<p align="center">
  <img src="assets/connect.png" width="720" alt="Connecting an AI app to DROP: pick what it may reach, then sign in with your phone number">
</p>

[DROP](https://letsdrop.net) is a cloud drive for files, photos, music and Office documents, with its servers in Iran.
Its MCP server lets your AI assistant find your files, read them, and make new Word, Excel and PowerPoint documents
right inside your DROP. There is nothing to install: it is a hosted server, and you sign in with DROP's own sign-in.

## Connect

Add this address to your AI app as a remote MCP server (Streamable HTTP):

```
https://mcp.letsdrop.net/mcp
```

Your app opens DROP's sign-in page. Enter your phone number and the five-digit code, then choose:

- **what it may reach**: all your files, or only some folders
- **what it may do**: read only, or read and write

The connection shows in DROP under **Account → Devices**. Sign it out there and the AI app is disconnected.

**Claude Code**

```bash
claude mcp add --transport http drop https://mcp.letsdrop.net/mcp
```

**Cursor, VS Code, Windsurf and others** (`mcp.json`)

```json
{
  "mcpServers": {
    "drop": { "url": "https://mcp.letsdrop.net/mcp" }
  }
}
```

**ChatGPT, Claude and other chat apps**: add a custom connector with the same address.
Step-by-step guides for 24 apps are on [letsdrop.net/mcp](https://letsdrop.net/mcp).

## What it can do

| Capability | What it does |
|---|---|
| `get_storage` | Plan, space used and left, and what this connection may reach |
| `list_folder` | Files and folders in a folder |
| `search_files` | Find files and folders by name (and songs by artist or album) |
| `read_file` | Text of PDF, Word, Excel, PowerPoint, text and code files; pictures come back as images |
| `upload_file` | Save a new file into DROP (up to 25 MB) |
| `create_folder` | Make a folder |
| `create_document` | Make a Word, Excel, PowerPoint, md, txt or csv file; Persian is set right to left |
| `edit_document` | Add text, rows or slides to an existing file |
| `create_share_link` | A public download link, with an optional expiry and password |
| `move_file` | Move files and folders |
| `rename_file` | Rename a file or folder |
| `delete_file` | Move to DROP's trash (nothing is deleted for good) |
| `restore_file` | Bring files back from the trash |
| `list_trash` | What's in the trash |

A read-only connection only sees the read capabilities.

## Try asking

- «قرارداد اجاره‌ای که توی دراپ دارم را پیدا کن و بگو کی تمام می‌شود.»
- «از این جلسه یک صورت‌جلسه‌ی Word بساز و توی پوشه‌ی «کار» بگذار.»
- «برای فایل «رزومه.pdf» یک لینک دانلود بساز که ۷ روز اعتبار داشته باشد.»
- "Summarise every PDF in my Contracts folder into one Excel sheet."

## Privacy and safety

- Your AI app never sees your DROP password or session. It gets its own tokens (OAuth 2.1 with PKCE), and every call runs as you.
- It can't step outside the folders you chose, or write when you chose read only.
- Deleting only moves to the trash.
- Your files stay on DROP's servers in Iran.

## About this repository

DROP is a hosted service, and the server's source code is not published. This repository is its public page:
how to connect, what it can do, and where to ask. Questions and problems: [open an issue](../../issues) or write to us from [letsdrop.net](https://letsdrop.net).

---

<div dir="rtl">

## فارسی

با سرور MCP دراپ، دستیار هوش مصنوعی‌تان (ChatGPT، Claude، Cursor و برنامه‌های دیگر) به فایل‌های دراپ شما وصل می‌شود: فایل‌ها را پیدا می‌کند، PDF و Word و Excel را می‌خواند و سند تازه می‌سازد.

نشانی `https://mcp.letsdrop.net/mcp` را در برنامه‌ی هوش مصنوعی‌تان اضافه کنید. با شماره‌ی موبایل وارد شوید و انتخاب کنید دستیار به همه‌ی فایل‌ها دسترسی داشته باشد یا فقط چند پوشه، و فقط بخواند یا تغییر هم بدهد. هر وقت خواستید، از «حساب ← دستگاه‌ها» قطعش کنید.

راهنمای کامل: [letsdrop.net/mcp](https://letsdrop.net/mcp)

</div>
