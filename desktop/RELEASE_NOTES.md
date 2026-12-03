# NOBARO v1.0.0: Your Digital Soul

> **This is a full rebrand and a full redesign.** Inspired by [LifeNote](https://github.com/mh3nj/lifenote) and rewritten from **PureBasic to pure Python** — same soul, brand-new body.

NOBARO is a peaceful, **fully offline** note engine. No cloud. No accounts. No ads. No algorithm. Just you, a blue screen, and a cursor.

---

## What's new in this release

- **ASCII art gallery with search & Inject** — press **F8** or hit the `[ART]` toolbar button. A live **search box** filters your collection by name as you type. Browse built-in art, **create**, **edit**, and **delete** your own pieces, then **Inject** any of them into your note editor on a fresh new line (double-click also injects).
- **Always-visible gallery navbar** — Inject / Create / Edit / Delete / Close stay on screen at any window size, and the preview no longer stretches the window (wide art scrolls horizontally instead).
- **Branded About dialog** — app logo plus full credits (developed by mh3nj, logo by parsegan.com, sponsored by dahgan.com).
- **Branded icon everywhere** — the NOBARO logo (`public/logo.png`) is now the window icon, the in-app logo, and the `.exe` icon.

## Features

- Unlimited notes per day with a rich-text editor (bold, italic, headings, colors, alignment, RTL)
- Mood tracking + 60-day mood bar
- XP, levels & achievements; daily streaks
- Sealed letters to your future self
- Full-text search, 📊 stats, mood graphs, calendars, word frequency
- Templates, media attachments, encrypted exports, automatic backups
- QBasic-style screensaver, cozy reading mode
- English + فارسی (Farsi) UI
- 5 themes: QBasic Classic, Green Phosphor, Amber Phosphor, Midnight, Paper

## How to run

1. Download `NOBARO_v1.0.0_windows_x64.zip`
2. Unzip anywhere
3. Run `nobaro.exe` — that's it. No installation, no Python required.

The app is **fully portable**: all your notes are saved in a `data/` folder next to the executable. Copy the whole folder to move NOBARO (and your memories) to another machine.

## Fixed in this release

- **About window was a giant empty box** — Tk can't render the 6000px source logo, so the About dialog was blowing up to 6000×6001px with nothing visible. It now shows a pre-sized logo copy in a clean, centered window
- **ASCII art gallery buttons were rendered off-screen** at default window sizes — they're now in an always-visible navbar at the top
- The **Import v2** button in Settings now actually imports your old LifeNote/NOBARO_NOTES.TXT data
- Autosave no longer stacks duplicate timers after changing settings
- Windowed (no console) executable with the NOBARO icon embedded
- Portable data directory for frozen builds

## Links

- Repository: [github.com/mh3nj/nobaro](https://github.com/mh3nj/nobaro)
- Mobile (Flutter): [github.com/mh3nj/nobaro-mobile](https://github.com/mh3nj/nobaro-mobile)
- Original inspiration: [github.com/mh3nj/lifenote](https://github.com/mh3nj/lifenote)

---

*Developed by [mh3nj](https://github.com/mh3nj) · [mh3n.com](https://mh3n.com)*
*Logo designed by [parsegan.com](https://parsegan.com) · Sponsored by [dahgan.com](https://dahgan.com)*
