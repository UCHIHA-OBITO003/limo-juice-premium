# Pseudocode

Plain-language pseudocode for the moving parts. It isn't the real code. It shows the logic.

---

## The hero journey (clock-driven)
```
state = { phase: "behave" | "transit", visit, t }
every frame (dt):
    if detail loop is on screen: hold (idle only), return
    t += dt
    if phase == "behave":
        play visit.behaviour's clip, with small random yaw/tilt on the head
        if t passes visit.contactAt: start the skin change at the contact point
        if t > visit.duration + pause: phase = "transit", t = 0
    if phase == "transit":
        play walk cycle
        conveyor += stepDistance * walkSpeed * dt     // the world moves, the feet stay planted
        if arrived at the next bottle: visit = planNext(), phase = "behave"

planNext():
    pick a behaviour by weight, but never one of the last two
    randomise its timing scale, pause and head jitter a little
```

## Skin colour change (shader idea)
```
for each point on the skin:
    d = distance from the contact point, warped by noise   // creeping fingers
    d += darkBandBias                                    // dark bands turn first
    cell = cell id from a noise-warped grid
    local = progress - d - small random delay per cell
    mix = smoothstep(0, 1, local)
    colour = mix(oldColour, newColour, mix) over the original texture's brightness
    while changing: push saturation up a little (flare), some cells flush pale first
    always: slow "breathing" saturation with a per-cell phase
```

## Page colour front
```
when skin change passes ~40%:
    origin = chameleon body position projected to the screen
    radius grows from 0 to cover the viewport (in viewport heights)
DOM elements (nav, card, picker, headline):
    each one switches to the new flavour when the radius reaches its position
3D ground: same circle, drawn in the ground shader
```

## One flavour, every channel
```
onShow = flavour the chameleon is wearing
when no change is running:
    assert skin == page == card == label == picker == onShow
    if not: log which channel disagrees
```

## Foliage exclusion
```
every frame:
    zones = screen silhouettes of visible bottles (grown ~6%)
          + rectangles of the title and the product card
    for each leaf / fruit / flower instance:
        if its screen position falls inside a zone: scale it to 0
```

## Branch bend
```
sag = static sag under the animal's position
on each foot landing: spring.velocity += kick
spring: ~2.5 Hz, settles in ~1 s
leaves, fruit, flowers follow the branch with a small lag
```

## Detail loop (scroll)
```
p = scroll progress through the pinned track, 0..1
BEATS = { rollOut, fruit, label, numbers, story, fall }   // fractions of p, shared by DOM and 3D

when p leaves 0:
    finish any running colour change now
    pick the hero bottle of the current flavour nearest the middle of the screen
for each beat:
    local = clamp((p - start) / (end - start))
    3D: move/rotate the bottle and the fruit for that beat
    DOM: reveal that beat's glass card / count up numbers / show the story line
in "fall":
    tip, spin end over end, drop back onto the same hero bottle
    crossfade the ground back to the hero colours
when p ≈ 1: scroll to the top silently; the frame already matches the hero
```

## Weather (GPU particles)
```
per flavour: one instanced mesh per particle system
vertex shader: position = f(time, instance seed) inside a box around the camera view
presence(f) fades in over ~2 s when f's skin change starts, out over ~1.5 s when the next one starts
toggle off: fade out, then skip the systems completely
```

## Liquid glass card
```
layers, bottom to top:
    backdrop blur + saturate, rim bent by an SVG displacement map
    tint = current flavour's card tint
    sheen at (pointerX, pointerY) relative to the card
    bright rim top-left, dark rim bottom-right
    content
hover: lift a little; press: squash
```

## Phone headline swap
```
when the flavour changes:
    split the old and new names into words
    each old word slides up out of a mask, each new word slides up in, staggered
```
