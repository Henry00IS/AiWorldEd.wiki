# MCP Server

Let an AI tool (such as Grok Build) look at and edit your level while the editor is open.

![MCP Server dialog](images/mcp-dialog.png)

**Where:** top toolbar, **MCP** button (far right). It turns orange while the server runs.

1. Click **MCP**, then **Start Server**.
2. Click **Copy URL**.
3. In your AI tool, add that URL as an HTTP MCP server. No password needed.
4. Click **Stop server** when you are done.

| Option | What it does |
|---|---|
| **Server** (desktop app only) | **Local Server (This Computer)** or **Online Server (Relay)**. The browser always uses the online server |
| **When the AI captures the view** | **Online Link (PNG, Recommended)**: full-quality image from a temporary link · **Embed in Response (JPEG)**: smaller image inside the reply, for AI that can't download images · **Local Link (PNG)**: desktop local server only, when the AI runs on this computer |
| **New Token** (online server) | Replaces the URL with a new one. Copy it to your AI tool again |

> **Keep the online URL private.** Anyone with it can edit your level while the server is started. The online server needs the editor to be online ([Collaborate](Collaborate) → **Connect**).
