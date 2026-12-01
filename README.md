# Limo Juice — cold-pressed juice website (making of)

A website for **Limo Juice**, a small cold-pressed juice brand with eight flavours and one mascot: a chameleon that walks along a branch, touches each bottle and turns the colour of the juice. The whole page changes colour with it.

![Limo Juice hero](screenshots/00-hero.gif)

This repo shows **how it was made**: screenshots of every part, the prompts used to build each section, the process, and pseudocode for the effects. The source code is private.

| | |
|---|---|
| **What** | A one-page 3D hero with a scroll "detail loop", plus Shop, Company, Reviews and Contacts pages |
| **Stack** | Next.js · React · React Three Fiber (three.js) · GSAP · Lenis · Tailwind · Zustand |
| **Built with** | Claude Code, driven by short prompts and screenshots, one section at a time |
| **3D** | Bottles, labels, fruit, the branch, the vine and the weather are all made in code. The chameleon is a CC BY model that we rigged and animated in Blender |
| **Video** | [screenshots/00-reel.mp4](screenshots/00-reel.mp4) is a 34-second silent showcase reel |

**Read next:**
- [PROMPTS.md](PROMPTS.md): the prompt for every section, plus the follow-up "fix this" prompts
- [HOW-WE-MADE.md](HOW-WE-MADE.md): the process, the decisions, and what was hard
- [PSEUDOCODE.md](PSEUDOCODE.md): how the moving parts work, in plain pseudocode

---

## Screenshots

### 1. Hero: the chameleon on the branch
A row of bottles on a living branch. The chameleon walks to the next bottle by itself, does something (touches it, climbs it, wraps its tail around it, flicks its tongue at it) and changes colour. The page, the card and the flavour picker follow.
![Hero](screenshots/01-hero-chameleon-on-the-branch.png)

### 2. The colour change
The new colour starts where the chameleon touches the bottle and creeps across its skin in patches. Once it has spread far enough, the page colour spreads out from the animal.
![Colour change](screenshots/02-colour-change-climb.png)

### 3. Detail loop: on the label
Scroll down and the bottle rolls out of the scene onto a clean stage of its own colour. Fruit pieces float around it, and a glass card lists what's in it.
![On the label](screenshots/03-detail-loop-on-the-label.png)

### 4. Detail loop: the numbers
The bottle turns while the numbers count up. Next comes one line of story, and then the bottle falls back into the hero, onto the branch it came from.
![Numbers](screenshots/04-detail-loop-numbers.png)

### 5. Shop: "Pick a colour."
Eight bottle cards. When you hover a card, the whole page takes on that flavour's colour.
![Shop](screenshots/05-shop-pick-a-colour.png)

### 6. Liquid-glass cart
The cart panel, the nav and the cards are "liquid glass": blur, a tint in the flavour's colour, a bent rim and a highlight that follows the pointer.
![Cart](screenshots/06-liquid-glass-cart.png)

### 7–8. On a phone
On a phone the flavour name becomes the headline, the scene sits lower in the frame, and the headline swaps with a masked word wipe when the colour changes.

<p>
<img src="screenshots/07-phone-hero.png" width="300" alt="Phone hero">
<img src="screenshots/08-phone-colour-change.png" width="300" alt="Phone colour change">
</p>

---

## Made with Claude Code
Every section began as a short prompt to Claude Code. Each one was then improved through several rounds of "here's a screenshot, fix this". The prompts in this repo are the recipe. They will get you a good first version, not this exact site. The tuned timings, the shaders and the rigged animal took a lot of rounds, and those stay with us.

**More half-baked builds and breakdowns on Instagram: [@adeptus.studio](https://instagram.com/adeptus.studio)**

---

*Chameleon model: "Chameleon" by Trouvaille (sketchfab.com/dashdu), CC BY 4.0. Rigged, animated and re-coloured by us. Fonts: Unbounded, Golos Text, JetBrains Mono (SIL OFL). The text in this repo is licensed CC BY-NC 4.0.*
