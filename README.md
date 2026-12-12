# Brief

A self-contained command-line RSS reader and article viewer in Python. Brief bootstraps its own virtual environment on first run, parses and stores articles in SQLite, and opens articles in a `yad` text window.

## Features

- **Guided bootstrapping:** Creates `~/.local/share/brief/venv` and prompts to install required packages on first run without a separate `requirements.txt` or setup script.
- **RSS feed & article storage:** Stores feed URLs and extracted articles in `~/.local/share/brief/news.db` using SQLite.
- **Chronological article ordering:** Lists dated articles first and places items without a publish date at the end, showing the article's publisher domain.
- **Flexible index selection:** Select single items, comma- or space-separated lists, ranges (`1-4`), or all items (`*`) based on the most recent `list` ordering.
- **Explicit item removal:** Remove feeds or saved articles with `rss remove` and `read remove` after confirmation.

## Requirements

- **Python 3** (with `venv` support; on Debian/Ubuntu, install `python3-venv` if needed)
- **`yad`** for displaying article text windows

Python dependencies (`feedparser`, `newspaper3k`, and `lxml_html_clean`) are installed into `~/.local/share/brief/venv` after confirmation (or automatically when `BRIEF_AUTO_INSTALL=1` is set).

## Installation

1. Save the full script below (for example, as `~/.local/bin/brief`) and make it executable:

   ```bash
   chmod +x ~/.local/bin/brief
   ```

2. Run `brief`:

   ```bash
   brief
   ```

On the first run, Brief asks to create the virtual environment and install dependencies before launching the `(Brief) ` prompt. Symlinks in `~/.local/bin` resolve to the real script path during re-execution.

## Usage

Start the interactive shell by running `brief`, then use any of the commands below.

### RSS Feeds (`rss`)

| Command | Description |
| :--- | :--- |
| `rss list` | List saved RSS feeds sorted by URL. |
| `rss add <URL>...` | Validate and add one or more RSS feed URLs. |
| `rss fetch <NUM> <FEED_IDS>` | Fetch up to `<NUM>` entries per selected feed and save new articles. |
| `rss remove <FEED_IDS>` | Remove selected feeds after confirmation. |

Examples:

```text
(Brief) rss add [https://example.com/feed.xml](https://example.com/feed.xml)
(Brief) rss list
(Brief) rss fetch 5 1
(Brief) rss fetch 3 1-2
(Brief) rss remove 2
```

### Articles (`read` & `url`)

| Command | Description |
| :--- | :--- |
| `read list` | List saved articles sorted by publish date (undated last) and ID. |
| `read <IDS>` | Open selected articles in `yad`. |
| `read remove <IDS>` | Remove selected articles after confirmation. |
| `url add <URL>...` | Download, parse, and save one or more article URLs directly. |

Examples:

```text
(Brief) read list
(Brief) read 1
(Brief) read 1-3
(Brief) read *
(Brief) read remove 1-3
(Brief) url add [https://example.com/article](https://example.com/article)
```

### Shell Commands (`help`, `exit`)

- `help` or `?` — List available commands or show usage for a specific command (`help rss`, `help read`, `help url`).
- `exit` (or `Ctrl+D`) — Close the database connection and exit Brief. `Ctrl+C` at the prompt also exits cleanly.

## Data & Environment Paths

- `~/.local/share/brief/venv` — Managed Python virtual environment.
- `~/.local/share/brief/news.db` — SQLite database storing `rss_feeds` and `article` records.