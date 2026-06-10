# Zen Casino Mahjong

A browser-based Mahjong Solitaire (Shanghai variant) in a single HTML file. Zero dependencies, zero build step, zero external assets. Open `index.html` and play.

**Live demo:** https://osgk.com/mahjong-claude/

![Status](https://img.shields.io/badge/status-v1.0-success)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Stack](https://img.shields.io/badge/stack-HTML5%20%2B%20CSS3%20%2B%20Vanilla%20JS-orange)

## The Aesthetic: Zen Casino

Carved ivory tiles on deep casino green felt, lit from above-left with warm diffuse light. Ink-brush symbols, ghost-button chrome, and a cinematic 14-degree camera tilt. Every texture (felt grain, ceramic tile noise, layered shadows) is generated with pure CSS gradients and inline SVG data URIs. No image files anywhere.

## How to Play

1. Clear all 144 tiles by removing matching pairs.
2. Only **exposed** tiles can be selected: nothing stacked on top, and at least one side (left or right) free.
3. Click a tile (it lifts with a gold glow), then click its twin. Both dissolve.
4. Seasons match any season. Flowers match any flower. Everything else needs an exact match.

### Controls

| Key | Action | Score impact |
|---|---|---|
| Click / Enter / Space | Select tile | Matched pair: +100 |
| H | Hint | -25 |
| U | Undo | -10 |
| (button) | Shuffle remaining | -50 |
| N | New game | resets |
| P | Pause | timer freezes |
| Escape | Close modal | none |

Win bonus: +(3600 - elapsed seconds), floored at zero. Score never goes negative.

## Features

- Hardcoded 144-tile Turtle layout across 5 layers (87 / 36 / 16 / 4 / 1)
- Correct exposure logic via footprint rectangle intersection, handles half-step tile offsets
- Win detection, deadlock detection with recovery (undo / shuffle / new deal)
- Floating HUD: score, moves, timer, remaining tiles
- Pause modal with settings: sound, animation intensity, hints
- Responsive: desktop, tablet, mobile (reduced tilt for tap accuracy)
- Accessible: keyboard navigation, ARIA labels with tile state, modal focus trap, `prefers-reduced-motion`
- Performance: animations only on `transform` and `opacity`, no frameworks, no rAF loops

## Architecture Notes

The core separation principle: **logic uses grid coordinates, CSS uses pixel positions, perspective is purely visual.**

- `tile.layer / row / col` drive all game logic
- `left / top / zIndex` drive all rendering
- The `rotateX(14deg)` tilt lives on the board wrapper only and never affects hit detection

Tiles occupy a 2x2 footprint on a half-step grid. Exposure uses true rectangle intersection rather than coordinate approximation, which is what makes the half-step wing tiles behave correctly.

## Run Locally

```
git clone https://github.com/lor3nzo/zen-casino-mahjong.git
cd zen-casino-mahjong
open index.html
```

That is the entire setup. Any modern browser (Chrome 100+, Firefox 100+, Safari 15+, Edge 100+).

## Roadmap

- Solvable board generator (reverse-pair placement, guarantees every deal is clearable)
- Inline SVG symbol set replacing Unicode glyphs
- Daily challenge via seeded PRNG
- Local best times, PWA install, sound design

## Credits

Created on 10-JUN-2026 by Lorenzo Geraci with Claude Fable 5 High (Anthropic), from a full agile build specification to shipped v1.0 in a single session, including a headless Chrome test suite that verified 39 consecutive pair removals, hint, undo, and deadlock recovery.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE) for the full text.
