# Architecture

Nobaro is two separate applications that share a concept and a data format, not a monolith.

I made this choice deliberately. A note-taking app used on a phone has different constraints than one used on a desktop. Rather than compromise both, I built each from scratch for its environment.

---

## Lot 1: Desktop (Python/tkinter)

```
nobaro/
├── main.py              # Entry point, App class, main loop
├── core/
│   ├── constants.py     # Paths, themes, moods, XP levels, quotes
│   ├── data.py          # Data models & stores (Note, Player, Achievement...)
│   ├── player_logic.py  # XP math, level names, achievement checks
│   └── utils.py         # Date utils, file I/O, XOR cipher, hashing
├── ui/
│   └── theme.py         # Theme manager, QBasic color schemes, editor tags
├── features/
│   ├── ascii_art.py     # ASCII art gallery + editor
│   ├── export.py        # Plain-text / encrypted .lne export, annual review, V2 import
│   ├── screensaver.py   # Animated screensaver with star-field & quotes
│   ├── settings.py      # Settings panel UI
│   ├── stats.py         # Statistics display
│   └── templates.py     # Note templates
├── assets/
│   ├── lang.py          # String resources (multi-language ready)
│   └── sounds.py        # Sound effect stubs
└── data/                # User data (JSON, notes, media, backups)
```

The desktop app is a single-window tkinter application. The editor supports rich text (bold, italic, underline, strike, highlight, color, heading levels), mood tagging, media attachments, and gamification (XP, levels, achievements, streaks).

### Why tkinter

Zero external dependencies. Ships with every Python install. Not pretty, but it works on Windows, Linux, and macOS without a single `pip install`. For a solo project that I want people to actually run, that matters more than pixel-perfect UI.

---

## Lot 2: Mobile (Flutter)

The Flutter companion lives in its **own repository**:

👉 **[github.com/mh3nj/nobaro-mobile](https://github.com/mh3nj/nobaro-mobile)**

It is a standard Flutter project targeting Android, iOS, web, Linux, macOS, and Windows, sharing the same data model and JSON storage format so notes stay portable between desktop and mobile. It also serves as the project's professional GitHub repo template.

---

## Data Format

Both apps store data as plain JSON files in a `data/` directory:

| File | Contents |
|------|----------|
| `notes/*.json` | Individual notes with content, mood, timestamps, media refs |
| `player.json` | Player state: XP, level, streak, settings, last open |
| `achievements.json` | Unlocked achievements and progress |
| `letters.json` | Sealed/future-dated letters |
| `backup/` | Timestamped snapshot of the above |

### Why JSON, not SQLite

- Human-readable. You can open a note file in any text editor.
- Git-friendly. Diff and version your notes.
- No schema migrations. Add a field and old files still work.
- The data volume is small. A lifetime of notes fits in a few megabytes.

The tradeoff is that querying requires loading files into memory. For a personal note app, that's fine.

---

## Encryption

Export uses a simple XOR cipher with a user-provided passphrase. The `.lne` format is:

```
NOBARO_ENCRYPTED_V1
<base64-encoded XOR-ciphered JSON>
```

This is not military-grade. It's enough to keep casual eyes out. If you need real encryption, use a tool like GnuPG on the exported file.

---

## Why Two Apps?

One codebase serving desktop and mobile usually means compromises. I'd rather have:

- A desktop app that feels like a desktop app (keyboard-driven, resizable windows, system tray)
- A mobile app that feels like a mobile app (touch-first, swipe gestures, adaptive layouts)

Sharing the data format means notes are portable. That's the only coupling I need.