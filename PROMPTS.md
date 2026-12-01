# Prompts

These are the prompts, one per section, written the way we gave them to Claude Code: short and specific, usually with a screenshot attached. Every first build was followed by a few "fix this" rounds. The useful ones are listed too, because most of the quality came from those rounds.

They give you the recipe. If you paste them in, you'll get a good first version of a site like this one, not this exact site.

---

## 0. Brief (first message)

> Build a website for "Limo Juice", a cold-pressed juice brand with 8 flavours: Blueberry & Raspberry, Blood Orange, Kiwi & Spinach, Mango & Passion Fruit, Beetroot & Apple, Pineapple & Ginger, Watermelon & Mint, Blackcurrant. The mascot is a chameleon that turns the colour of whatever juice it touches. Next.js + React Three Fiber for the 3D, GSAP and Lenis for motion, Tailwind for layout. Each flavour gets its own palette (ground, ink, card tint, fruit colours), stored as CSS variables in one tokens file. The 3D scene reads the same tokens, so no colour is written twice. Fonts: a wide display face for headings, a clean grotesk for body, a mono for small labels. All the content (flavours, prices, ingredients, nutrition, story lines) goes in one data file. No stock photos. Draw the bottle, the label and the fruit in code.

## 1. The bottle

> Make a 330 ml juice bottle in three.js from a lathe profile: rounded shoulder, short neck, cream screw cap. The glass is thin and clear: a transparent shell with a fresnel edge and two long studio strip highlights. Inside is a separate liquid mesh with a meniscus at the top, pulp flecks, and colour that gets deeper toward the base. The label is white ink printed straight onto the glass, drawn on a canvas: flavour name, "No. 02", "330 ml · cold-pressed" and a big wordmark at the bottom. Print on the far side must not show through the juice.

Follow-ups:
> The glass looks like plastic. Take out all the diffuse light. Glass should only reflect, and what's behind it should come through untouched.
> Add condensation beads below the shoulder only. They should only add light, never darken the juice.

## 2. Hero: the chameleon journey

> The hero is a row of bottles standing on a long branch, side-on. A chameleon walks along the branch from bottle to bottle by itself. Use a clock for this, not the scroll. At each bottle it does one behaviour, picked at random (touch it with a front foot, climb it, wrap its tail round it, inspect it, flick its tongue at it), then walks on. The feet have to stay planted on the branch while it walks. Move the branch and the bottles under it instead of sliding the animal. Big "Limo Juice" wordmark on the left, a glass product card on the right with name, price and Buy, a flavour picker at the bottom left.

Follow-ups:
> It moonwalks. Match how fast the branch moves to how far one step goes.
> It does the same thing twice in a row. Don't repeat the last two behaviours, and vary each one a little (head yaw, timing).
> Leaves are covering the bottles and the wordmark. Hide any foliage that lands in front of a bottle's silhouette or over the card and title.

## 3. The colour change

> When the chameleon touches a bottle, its skin changes to that flavour's colour. The change begins at the point of contact and creeps outward in irregular fingers. The dark bands change first and the pale flanks last. A few patches hold on to the old colour for a moment. While it's changing, the colour should briefly over-saturate. Once the skin is about 40% changed, the page colour spreads out from the chameleon's position on screen like a ripple, and the nav, card, picker and headline take the new colour as the ripple reaches them.

Follow-up:
> The picker says Mango but the chameleon is still purple. Make every channel (skin, page, card, label, picker) show the same flavour whenever no change is running, and add a self-check that logs it if they don't match.

## 4. The living plant

> The branch is code-drawn: tapered twisted tubes with a bark shader (spiral grooves, pale ridges), side twigs and a vine with curly tendrils wrapped round it. Leaves, fruit and flowers are instanced. Each flavour has its own foliage (oranges for blood orange, berries for blueberry, a cut-open watermelon showing pink flesh…). When the colour changes, the old fruit and flowers close up and drop, and the new ones bud and bloom, spreading out from the contact point. The branch sags a little under the animal and bounces when a foot lands.

## 5. Weather per flavour

> Each flavour brings its own weather, and there's a toggle to turn it on (off by default): mist for blueberry, low sun and pollen for blood orange, rain on the glass for kiwi, heat shimmer and butterflies for mango, falling leaves for beetroot, sun shafts for pineapple, fireflies for watermelon, snow and frost for blackcurrant. Do all of it with instanced particles animated in the vertex shader, so there's no per-frame CPU work. When the toggle is off, nothing runs.

## 6. Detail loop (scroll)

> Scrolling down from the hero starts a pinned "detail loop". The bottle of the current flavour rolls out of the hero onto a clean stage in its own colour. Then come the beats: fruit pieces flying round it, "On the label" with three ingredient lines in a glass card, the nutrition numbers counting up, and one line of story in big type. Then the bottle tips, spins and falls back into the hero, landing on the same bottle it left, and the page silently resets to the top. Use one beat map (fractions of scroll progress) that both the DOM and the 3D read from.

Follow-ups:
> While the loop is playing, hold the hero: no walking, no colour change. Resume about a second after I'm back on the hero.
> If a colour change is halfway through when I scroll, finish it first, so the loop explains the flavour the chameleon is actually wearing.

## 7. Liquid glass UI

> Make all the cards, the nav and the cart "liquid glass": backdrop blur + saturate, a rim that bends what's behind it (SVG displacement filter), a tint in the current flavour's colour, a soft highlight that follows the pointer, and a bright top-left edge with a dark bottom-right edge. Buttons lift a little on hover and squash when pressed.

## 8. Pages

> Shop: "Pick a colour." with 8 bottle cards; hovering a card turns the whole page to that flavour. Cart drawer with quantity steppers, a progress bar toward free delivery, and totals. Company: the morning timeline (press at 05:00, delivered by 10:00) with a clock dial. Reviews: a big rating card and quote cards tagged with their flavour. Contacts: a form with inline errors and a thank-you state.

## 9. Phone

> On phones, make the flavour name the headline instead of the wordmark, put the weather toggle in the header as an icon, frame the scene lower so the chameleon and the bottle fit, and dock the product card at the bottom. When the flavour changes, swap the headline with a masked wipe, word by word.

## 10. Performance and QA

> Measure the frame rate with a headless browser on a laptop profile and a throttled phone profile, with weather on and off. Then fix what the numbers show. Take screenshots at 1440×900 and 390×844 after every change. Check the colour contrast of every flavour's text on its own ground.

---

## What isn't in here (on purpose)
- The exact shader maths (skin change, glass, liquid, weather) and the tuned timings
- How the chameleon was rigged and animated in Blender, and the contact numbers for each clip
- The camera choreography and easing values
