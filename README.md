# One-Line Flappy Bird

A stylized, playable Flappy Bird clone written in **literally 1 line** of HTML, CSS, and JavaScript — **1,864 bytes raw** (**1,131 bytes gzipped**), zero dependencies.

**[Play Live](https://jashndx.github.io/one-line-flappy/)**

## Features
- Sky vertical gradient with drifting 3-puff clouds
- Shaded green gradient pipes with dark outlines and lip caps
- Scrolling striped grass and ground
- Tilted bird with animated wing, eye, pupil, and beak
- Start screen, bold outlined score, Game Over overlay, and persistent high score (`localStorage`)
- Tap, click, or press any key to flap (held key repeat ignored) and instant retry

## Size Progression
| Version | Lines | Raw Size | Gzipped |
|---|---:|---:|---:|
| Initial minimal (flat squares) | `1` | `718 B` | — |
| Stylized v1 | `1` | `2,748 B` | — |
| Golf pass 1 | `1` | `2,100 B` | — |
| Golf pass 2 (zero-loss) | `1` | `2,032 B` | `1,232 B` |
| **Golf pass 3 (current)** | **`1`** | **`1,864 B`** | **`1,131 B`** |

## Code-Golf Techniques Used
- **`with(c.getContext\`2d\`)`** scoping to drop the `ctx.` prefix everywhere
- **Single-letter micro-wrappers** (`C`, `O`, `P`, `K`, `F`, `R`, `A`, `E`, `T`)
- **Tagged template calls** (`` C`#fff` ``, `` O`#123` ``) coerced to color strings by Canvas WebIDL
- **Property-name caching** (`a='addColorStop'`) for gradient stops
- **3-digit hex colors** (`#3bf`, `#cff`, `#fd3`, `#fa0`, `#f60`, etc.)
- **Beak draw-order trick** (drawn behind the body to drop `closePath()`)
- **Dimension & center constants** (`W=320, H=424`, center `160` baked into `T()`)
- **Ternary angle clamping & branch golf** (`v<-5?-.5:v>11?1.1:v/10`, `m-1||(...)`)
- **Full-circle shortcut** (`7` radians instead of `Math.PI * 2`)

## Credits
Built and code-golfed with **Gemini Helium**.
