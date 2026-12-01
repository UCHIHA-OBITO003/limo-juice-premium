# How we made it

## 1. One idea first
We started from one idea: a chameleon that turns the colour of the juice it touches. Everything else came from that. There are eight flavours, so eight palettes, and the page has to change colour along with the animal. Before any layout, we wrote every flavour's palette as tokens and put every flavour's content in one data file.

## 2. One source of colour
The page colours live as CSS variables, one set per flavour. The 3D scene reads those same variables through a hidden probe element. That way the 3D ground, the bottle's juice, the label ink and the glass tint can never disagree with the DOM. A small script checks the contrast of every flavour's text against its own ground.

## 3. References → plan → build
- **References:** premium drinks campaigns (macro glass, studio strip lights), nature footage of chameleons changing colour, and liquid-glass UI.
- **Plan:** a written beat list for the hero journey and for the detail loop, with the timing as fractions, before we wrote any code.
- **Build:** one section at a time, each from a short prompt (see [PROMPTS.md](PROMPTS.md)). Then we took a headless screenshot at laptop and phone size and sent a "fix this" prompt. Most sections took 3–6 rounds.

## 4. Drawn in code
Nothing on the site is a stock model or a stock photo, apart from the chameleon:
- **Bottle:** a lathe profile, a glass shell, a liquid mesh with pulp and a meniscus, and the label painted on a canvas.
- **Fruit, branch, vine, leaves, flowers:** procedural geometry, instanced.
- **Weather:** instanced particles, animated entirely on the GPU.
- **Chameleon:** an open-licence (CC BY) model. We rigged it in Blender (run headless from a script) and gave it a walk cycle plus the behaviours (touch, climb, tail-wrap, inspect). The colour is a shader tint applied over its original texture while the site runs.

## 5. A clock for the hero, the scroll for the details
The hero journey runs on a clock, as a small state machine (behave → walk → behave…), so it keeps going without anyone touching it. Only the detail loop is driven by the scroll. Both are read every frame from one shared state object, so the 3D scene and the DOM never drift apart.

## 6. What was hard
| Problem | What fixed it |
|---|---|
| The chameleon slid ("moonwalked") along the branch | Keep the animal in place and move the branch and bottles at exactly the distance one step covers |
| The colour change looked like a fade | Start it from the contact point, give it noise-warped fingers, change the dark bands first, and add a short over-saturation |
| The picker, the card and the animal sometimes showed different flavours | One "which flavour is on show" value, plus a self-check that logs any channel that disagrees |
| Leaves covered the bottles and the wordmark | Exclusion zones: each bottle's screen silhouette and the DOM title/card rectangles, with foliage culled inside them |
| The glass looked like plastic | No diffuse light at all: only fresnel, reflections and two strip highlights |
| The detail loop broke if you scrolled during a colour change | Finish the change instantly when the loop starts, and hold the hero while the loop plays |
| Weather cost frames on phones | Vertex-shader particles with no CPU work, and nothing running at all when the toggle is off |

## 7. Checks before each hand-off
- Headless screenshots at 1440×900 and 390×844 after every change, plus contact sheets of every behaviour and every detail-loop beat.
- A frame-rate run with weather on and off, on a laptop profile and a throttled phone profile.
- A long stress run of the detail loop (scroll down, back up, repeat) to catch state that drifts out of sync.
- Reduced-motion versions of the hero and the detail loop.

## Tools
Claude Code (all of the code), Blender (rig and animation, run from scripts), Playwright (headless screenshots and the showcase reel), ffmpeg (the reel).
