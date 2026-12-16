<p align="center">
  <img src="docs/lumacade-logo.svg" alt="Lumacade" width="620">
</p>

<p align="center">
  <b>ROM manager and media scraper for RetroBat, LaunchBox and Playnite</b><br>
  Identifies every game and downloads text, cover art, 3D boxes, logos, videos and manuals, organizes everything by system and moves your collection from one frontend to another without losing anything. Dark console-style interface.
</p>

---

## What Lumacade does

- **Scraper with 7 sources**: ScreenScraper, LaunchBox, IGDB, TheGamesDB, Steam, SteamGridDB and ArcadeItalia, with a configurable order per system type (consoles, arcade and PC).
- **Recognizes the ROM** by file name, by parts of the name, or by the file signature (CRC/MD5/SHA1).
- **Review queue** for uncertain games: you pick the right match or search with another name.
- **Manual editing** of all text and media for each game.
- **Hidden games**: BIOS, ZZZ(notagame) and system files are hidden from the list automatically, in Lumacade and in the frontend; you can also hide anything you want and bring it back whenever you like.
- **AI translation** of descriptions into Portuguese, locally (LM Studio, Ollama) or in the cloud.
- **Videos** trimmed and converted, with NVIDIA GPU acceleration.
- **3D boxes** built from the 2D cover, with templates for Steam, Switch, Switch 2, PlayStation and arcade.
- **Three libraries**: scrape and write straight into RetroBat, LaunchBox or Playnite.
- **Migration between frontends**: RetroBat/EmulationStation, Pegasus, LaunchBox, Playnite and Lutris, in any direction, with an option for **links** so several frontends share the same media without using disk space twice.
- **Dark console-style interface** that scales from 1366x768 up to 4K with Windows scaling.
- **Safety**: backs up the frontend files before writing, and nothing is deleted without confirmation.

> Inspired by ARRM (Another Recalbox ROM Manager). Lumacade was previously called ROMdex, and started out as Vitrine: the config folders keep the Vitrine name so existing users don't lose anything.

## Download and first run

1. Get the latest version at https://github.com/sagaopc/Lumacade/releases/latest - download `Lumacade-windows.zip`, extract it and open `Lumacade.exe`. No install, no Python needed (Windows 64-bit).
2. On the first run it finds RetroBat by itself. If it doesn't, or if you use LaunchBox or Playnite, pick the library from the button at the top left.
3. In **Settings > Sources**, fill in the accounts you want to use. LaunchBox, Steam and ArcadeItalia work without an account.
4. Close the frontend (RetroBat, LaunchBox/Big Box) and click **Fetch data**. Choose the games, the text and the media, then click **Start**.
5. Games that aren't recognized with confidence go to **Review**.

## Features in detail

### Data fetching (scraper)

| Source | What for | Account |
|---|---|---|
| ScreenScraper | Consoles and arcade; recognizes the ROM by file; text, videos, manuals | Free user + developer credentials |
| LaunchBox | Consoles, PC and arcade; 2D/3D covers, logos, fanart, video | Not needed (database downloaded once) |
| IGDB | Consoles and PC | Free Client ID/Secret |
| TheGamesDB | Consoles | API key |
| Steam | PC games, description, trailers | Not needed |
| SteamGridDB | Vertical covers, logos and backgrounds from the community | Free key |
| ArcadeItalia | Arcade/MAME by ROM name | Not needed |

- **Text**: name, description, release date, developer, publisher, genres, players and rating.
- **Media**: cover, 3D box, logo (marquee), screenshot, title, fanart, video and manual.
- **Priority**: the first source that has a field wins, the others fill in what's missing.
- **Minimum similarity** is adjustable (default 85%): above it the game is accepted on its own, below it goes to review.
- Options to **skip complete games**, **overwrite or keep** what already exists, and **fetch only text** or **only media**.

### Review

Lists the uncertain games, shows the candidates from each source side by side, and lets you use the right match, search with another name, or skip.

### Manual editing

Click a game to open the **Info**, **Description** and **Media** tabs. You can change any text and swap or remove each media item (with **Auto-save media** on, a swap is written right away; off, it waits for **Save** or Ctrl+S, which also saves the text). Lumacade remembers the system and the game you were on, even after fetching data, reloading or closing the program. The view switches between **Covers** and **List**, with search by name.

### Hidden games

- **By default**, non-games are hidden: BIOS, ZZZ(notagame) entries from MAME/FBNeo, test and system programs, and installers in PC game folders. You can turn it off in **Settings > General**.
- **Hide the selection**: the **Hide** button, right-click or Ctrl+H.
- **See the hidden ones for now**: the **Hidden** button. They appear dimmed.
- **Show again**: select the hidden games and click **Show again**. A file that Lumacade hid by itself and you brought back is not hidden again.
- Hidden also applies in the frontend (RetroBat, LaunchBox and Playnite). On migration, what is hidden stays hidden at the destination (Pegasus has no such option).
- Hiding deletes nothing: the file stays on disk and data fetching simply skips hidden games.

### AI translation

Translates descriptions into Portuguese, automatically after fetching or with the **Translate with AI** button. Works with any server compatible with the OpenAI API: **LM Studio** or **Ollama** on your PC (free), OpenAI, OpenRouter or Gemini (with a key). There's a **Test** button in settings.

### Videos

- A clip of up to 60 s at 720p and 5 Mbps (adjustable), skipping the intro.
- Sources in a configurable order: ScreenScraper, LaunchBox, ArcadeItalia, Steam, IGDB and a YouTube search.
- Uses the NVIDIA GPU (NVENC) when available.
- ffmpeg, yt-dlp and Deno are downloaded automatically on first use.

### 3D boxes

Builds 3D boxes from the 2D cover (for arcade, from the flyer):

| Template | Default for |
|---|---|
| Steam box (Steam badge and spine) | Windows/PC and recomps |
| Nintendo Switch case | Switch |
| Switch 2 case (red borders and band, game art below) | Switch 2 |
| Blue PlayStation case | PS4 and PS5 |
| Arcade box (flyer on front, marquee on top, title on the side) | MAME, TeknoParrot, Naomi and others |
| Generic box with the spine in the console color | Xbox and the rest |

- **During fetching**: if the source has no 3D box, it is built from the downloaded cover.
- **3D boxes button**: builds them for games that don't have one yet, with a preview and a per-system template choice.
- The 2D cover used is kept so the box can be rebuilt later without downloading again.

### Libraries: RetroBat, LaunchBox or Playnite

The button at the top left chooses which library the screen shows and where fetching writes. Fetching, review, editing and 3D boxes all work the same in the three.

- **LaunchBox**: close LaunchBox and Big Box before fetching, because they rewrite their data on close.
- **Playnite**: the list comes from an extension Lumacade installs. With Playnite open, it exports when Lumacade asks and takes in the changes by itself, in batches, without freezing Playnite.

### Migration between frontends

Moves games, text and media between RetroBat/EmulationStation, Pegasus, LaunchBox, Playnite and Lutris, in any direction, in three steps: source and destination; what to migrate (platforms, fields, media and how to carry it); preview and migration with on-screen progress.

- **Links**: the destination uses the same file as the old frontend, without using disk space twice. Across different drives you need Windows Developer Mode; without it, the media is copied and Lumacade says so.
- **LaunchBox**: platforms are placed in the right categories, and there's an option to use the 3D box as the front cover.
- Destination files are backed up first. ROMs and executables are not copied.

## Safety

- **No server, no telemetry, no hidden updates.** Lumacade only talks to the data sources, to GitHub (to download ffmpeg, yt-dlp and Deno) and to the translation server you configure.
- **Verified tools:** ffmpeg, yt-dlp and Deno are only used if the SHA-256 matches the one published by the project itself; otherwise the file is deleted.
- **Source data treated as untrusted:** only http/https addresses are downloaded; file names and extensions are sanitized; manuals are only saved if they are real PDFs; downloads have a size limit.
- **Open with the system** (button on media) only opens images, videos and PDFs, never programs.
- **API keys** stay in your config and are only sent over https (the translation one can also go to a server on your PC or local network).

## Where things are

- Settings: `%APPDATA%\Vitrine\config.json`
- Cache (LaunchBox database, video tools): `%LOCALAPPDATA%\Vitrine`
- Backups: next to the gamelist in RetroBat; in `Data\Backups\Vitrine` for LaunchBox

## What's new

What changed in each version is shown in each Release's description, at https://github.com/sagaopc/Lumacade/releases

---

This repository holds only the downloads. Lumacade is closed-source. It does not include games, ROMs or BIOS: use your own copies. The data and media come from the sources listed above, subject to each one's rules.
