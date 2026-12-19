# Corkboard

A detective-style corkboard for organizing projects, research and articles: sticky notes, red thread, sections, images, drawings and embedded videos. It's one HTML file with no server. Your boards are saved as plain files in a folder on your own computer, and they never leave it.

**Open it:** https://abarker02.github.io/corkboard/ (Chrome or Edge)

## What it does

- **Notes** with a handwritten look, in five kinds: idea, source, key point, question and task. Each can have a title, notes, a clickable link, a status and tags.
- **Thread (C):** drag from anywhere on one card to another; the thread snaps to each card's pin, even if you let go just outside the card, and hangs like real string. Label it ("supports", "contradicts", "then") and pick its colour to show the type of connection; new threads use the last colour you picked.
- **Fonts:** choose the note style from the top bar: handwritten, quick scribble, neat print, marker, typewriter or clean. Threads fade slightly wherever they cross text so notes stay readable.
- **Sections:** named areas that group cards and move with what's inside them.
- **Drawing:** a pen (D), a highlighter (Shift+D) with colour swatches, and an eraser (E).
- **Images:** upload, paste or drag them in.
- **Embeds:** paste a YouTube, Vimeo or Spotify link and it becomes a playable card, or embed any web page that allows it.
- **Multi-select:** drag a box on empty cork, Shift+click to add, Ctrl+A for everything, Ctrl+D to duplicate.
- **One board per project,** with a sidebar and a Ctrl+K quick switcher.
- **Templates:** project plan, article investigation, and an AI development outline.

## Your data stays on your computer

Click **Choose folder** and pick an empty folder, such as `Documents/Corkboard`. The app saves:

- `boards/<name>.json`: the board itself
- `boards/<name>.md`: a readable summary, rewritten on every save
- `boards/INDEX.md`: a list of all your boards
- `images/`: pictures you've added
- `AI-GUIDE.md`: instructions for AI assistants

Nothing is uploaded. This repository holds only the app. Without a folder, boards are kept in your browser's storage.

## Works with any AI

Because boards are plain files, any AI assistant that can read your files (Claude, ChatGPT and others) can summarize, reorganize or add to them. `AI-GUIDE.md` explains the format. Cards an AI adds without a position land in an inbox column for you to place, and the open board picks up the changes within a few seconds.

## Shortcuts

| Key | Action |
|---|---|
| V | Select |
| H, or hold Space | Pan |
| N | Note |
| C | Thread |
| D / Shift+D | Pen / highlighter |
| E | Eraser |
| Ctrl+A / Ctrl+D | Select all / duplicate |
| Delete | Remove the selection |
| Ctrl+Z | Undo |
| Esc | Leave a text box, or clear the selection |
| Scroll | Zoom |
