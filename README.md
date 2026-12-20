# The Clockmaker's Study

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

A complete one-room escape game in a single static HTML file — no network
requests, no external assets, keyboard + mouse. You wake at a clockmaker's
desk at night; three locks stand between you and the door.

## Play

Open `game/index.html` in a desktop browser, or serve it:

```
node serve.ts        # http://localhost:8080
```

Click around the room. Click an inventory item to select it, then click
where to use it. Keys `1`–`6` select items, `H` asks for a hint, `Esc`
closes a panel. A timer runs; hints are counted; WebAudio clicks and
chimes can be muted from the header.

## The room

One lamplit study in a single frame: a stopped clock, a moonlit painting,
a bookshelf, a desk with a 3-dial drawer and a padlocked cabinet, a wall
safe with a glowing keypad, a barred window, a plant, a rug, a cat, and
the EXIT door with its golden lock. Every object answers a click.

## Solution (spoilers)

1. The clock stopped at **7:24** — set the desk drawer's dials to **7-2-4**.
   Inside: a silver key and a note ("What the moon saw, the painting
   remembers. Four digits.")
2. Select the **silver key**, click the **cabinet** — a UV torch.
3. The painting *"Moonrise over the yard"* is dated **1847** — the safe
   keypad code. Inside: the golden key and a ruby.
4. Select the **golden key**, click the **EXIT door**. Escaped.
   (Optional: dig in the plant pot for a lucky coin.)

## Entry layout

- `main.ts` — Node 22 entrypoint; copies `game/` + `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the
  vendored make.fun library.
- `vendor/makefun-game.ts` — copied unchanged from the official kit.
- `game/index.html` — the whole game (inline SVG room, CSS, JS).
- `screenshots/` — four real renders of the game (room, dial drawer,
  safe keypad with inventory, escape ending).

MIT licensed.
