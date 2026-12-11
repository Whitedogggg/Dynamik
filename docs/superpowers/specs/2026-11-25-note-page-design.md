# Note page — design

**Request (2026-11-25):** "phát triển tính năng mới Note ghi chú công việc trên máy tính, tạo plan trước nhé."
Chosen from three options: **Quick notes** (sticky-note list), plus **a quick-open shortcut**,
**turn copied text into a note**, and **mark done**.

## Why / what it is for
Jot a short work note in a second without leaving what you are doing, see it on the notch, copy it
back out later. Not a document editor, and not a second To-do (no times, no reminders).

## Goals
- A new page **Note** (after To-do in the default order): an input line on top, the notes below,
  pinned first, then newest first.
- Type + **Enter** saves a note; empty or whitespace-only text is ignored.
- **Click** a note copies its text ("Copied" for a moment); **drag** it out to a chat box or file,
  like a Clipboard item.
- **Right-click** a note: Pin / Unpin, Done / Not done, Delete.
- **Done**: a circle on the left of each note; a done note is struck through, dimmed, sinks below
  the open ones, and is removed 3 days after it was done.
- **From clipboard**: a button beside the input turns the text now on the clipboard into a note
  (respecting the "don't keep" privacy flag the Clipboard already honours; nothing happens when the
  clipboard holds no text).
- **Shortcut Ctrl+Alt+N**: opens the notch on the Note page with the cursor in the input; Esc
  leaves. Reported in Settings › General › Shortcuts like the other two, including "taken by
  another app".
- All new phrases in English, Tiếng Việt, 中文, Français.

## Non-goals
Titles, long multi-line documents, search, folders/tags, reminders, sync, rich text.

## Anti-goals (a failure even if it works)
- Losing a note: an app crash or a power cut must not lose notes already saved (write-then-rename,
  as every other data file).
- A user's custom page order or hidden pages reset by the new page.
- The notch closing under the cursor while typing a note.

## Decisions (my calls — say if any is wrong)
1. **Storage:** `%LOCALAPPDATA%\MyNotch\notes.txt`, one note per line:
   `created_unix|flags|text` — flags `p` (pinned), `d<YYYY-MM-DD>` (done that day); text escaped
   with the existing `esc`/`unesc` (newlines, backslashes). **Plain text**, like `tasks.txt` (not
   encrypted). Notes can hold private work details; encrypting with DPAPI like the Gemini key is
   possible but makes the file unreadable outside the app.
2. **Limits:** a note is cut at 500 characters; at most 200 notes kept (the oldest done ones go
   first, then the oldest open ones).
3. **Display:** one line per note, cut with "…" (the full text is copied/dragged); the page scrolls.
4. **Page order:** a saved order that lists every *old* page (0–7) gets Note appended, so custom
   orders and hidden pages are kept. The page can be hidden in Settings › General › Pages.
5. **Shortcut:** Ctrl+Alt+N, registered like Ctrl+Alt+Space / Ctrl+Alt+T in `tray.rs`.

## Approaches considered
- **Quick notes (chosen):** fits the 548 × 184 page, least code, matches "jot it now".
- Daily log: one free-text page per day — good for a work diary, but needs a taller editor.
- Notebook with titles: list + editor in a Settings-sized panel, search — most capable, most work.

## Left to the builder
Exact colours/spacing (follow the Shelf/Clipboard and To-do look), the input's placeholder text,
the icon for "from clipboard".
