# Brief

A self-contained command-line RSS reader and article viewer in Python. Brief bootstraps its own virtual environment on first run, parses and stores articles in SQLite, opens them in a `yad` text window, and optionally reads them aloud via `ftts`.

## Features

- **Zero-config bootstrapping:** Creates `~/.local/share/brief/venv` and installs required packages on first run without a separate `requirements.txt` or setup script.
- **RSS feed & article storage:** Stores feed URLs and extracted articles in `~/.local/share/brief/news.db` using SQLite.
- **Flexible index selection:** Select single items, comma- or space-separated lists, ranges (`1-4`), or all items (`*`) based on the most recent `list` ordering.
- **Text & audio reading:** Displays articles in `yad` with optional text-to-speech playback through `~/.local/bin/ftts`, stopping playback and cleaning up temporary files when the window closes.
- **Optional post-view cleanup:** Append `-` to `read` commands to delete viewed articles after closing the viewer.

## Requirements

- **Python 3** (with `venv` support; on Debian/Ubuntu, install `python3-venv` if needed)
- **`yad`** for displaying article text windows
- **`~/.local/bin/ftts`** (optional) for text-to-speech audio playback

Python dependencies (`feedparser`, `newspaper3k`, and `lxml_html_clean`) are installed automatically into `~/.local/share/brief/venv`.

## Installation

1. Save the script (for example, as `~/.local/bin/brief`) and make it executable:

   ```bash
   chmod +x ~/.local/bin/brief
   ```

2. Run `brief`:

   ```bash
   brief
   ```

On the first run, Brief creates the virtual environment and installs dependencies before launching the `(Brief) ` prompt.

## Usage

Start the interactive shell by running `brief`, then use any of the commands below.

### RSS Feeds (`rss`)

| Command | Description |
| :--- | :--- |
| `rss list` | List saved RSS feeds sorted by URL. |
| `rss add <URL>...` | Validate and add one or more RSS feed URLs. |
| `rss fetch <NUM> <FEED_IDS>` | Fetch up to `<NUM>` entries per selected feed and save new articles. |
| `rss - <FEED_IDS>` | Delete selected feeds after confirmation. |

Examples:

```text
(Brief) rss add [https://example.com/feed.xml](https://example.com/feed.xml)
(Brief) rss list
(Brief) rss fetch 5 1
(Brief) rss fetch 3 1-2
(Brief) rss - 2
```

### Articles (`read` & `url`)

| Command | Description |
| :--- | :--- |
| `read list` | List saved articles sorted by publish date and ID. |
| `read <IDS> [-]` | Open selected articles in `yad` with `ftts` audio (append `-` to delete after viewing). |
| `read audio <IDS> [-]` | Same as `read <IDS>`, explicitly enabling audio. |
| `read show <IDS> [-]` | Open selected articles in `yad` without audio. |
| `read - <IDS>` | Delete selected articles after confirmation. |
| `url add <URL>` | Download, parse, and save a single article URL directly. |

Examples:

```text
(Brief) read list
(Brief) read 1
(Brief) read 1-3 -
(Brief) read show 2
(Brief) read *
(Brief) url add [https://example.com/article](https://example.com/article)
```

### Shell Commands (`help`, `exit`)

- `help` or `?` — List available commands or show usage for a specific command (`help rss`, `help read`).
- `exit` (or `Ctrl+D`) — Close the database connection and exit Brief.

## Data & Environment Paths

- `~/.local/share/brief/venv` — Managed Python virtual environment.
- `~/.local/share/brief/news.db` — SQLite database storing `rss_feeds` and `article` records.
- `~/.local/bin/ftts` — External text-to-speech script invoked during audio playback.