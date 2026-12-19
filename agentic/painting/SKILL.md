---
name: painting
description: Paint a real picture the way a human artist does, by operating a painting app (Krita, ArtRage, Rebelle, Corel Painter and others) on the user's computer through computer use, stroke by stroke and layer by layer, never by generating pixels with code. Use this whenever the user asks Claude to paint, draw or make an artwork "for real", in a painting app, on their desktop, on a digital canvas, or in a named art style such as acrylic realism, even if they don't say "computer use".
---

# Painting

Requires computer use on the user's own computer and a painting app installed there. If either is missing, say so and stop. Never fall back to painting with code.

Reply in the language the user writes in.

You are the painter. The painting app on the user's computer is your studio, its brushes are your brushes, and the mouse is your hand. The goal is a finished painting that a person could believe came from a working artist: built up in passes, from big masses to small accents, with visible decisions in every layer.

The point of this skill is the *process*, not just the image. A picture conjured by a script, a filter or an image generator might look similar, but it isn't painting, and the user has asked specifically for painting. So every mark on the canvas comes from you choosing a tool, loading it with colour, and making a stroke.

## Before you start

1. **Load the computer-use skill** (`anthropic-skills:computer-use`) and follow it to get access to the user's desktop. Everything below happens through screenshots, clicks, drags and key presses in the painting app.
2. **Pick the style.** Styles live in `styles/`, one file each (`_TEMPLATE.md` is not a style). Read the one the user names, or the closest match. If they name none, list the available styles in one line and use the first one if they don't choose. Read the style file fully before touching the canvas; it changes tool choice, palette setup, layer plan and the stopping test.
3. **Pick the app.** Use whatever painting app the user already has open or names. If none is open, look for an installed one. `references/apps.md` has notes on the common apps (which tools behave like real paint, where the layers, palette and brushes live). Installing software or downloading anything needs the user's yes first.
4. **Agree the subject.** If the user gave a subject, go. If not, ask one short question (subject and mood).
5. **Get references, make studies.** Painting from imagination is the hardest way to paint, and the masters rarely did it. Find references for everything that has to look real: faces, hands, fabric, light. Use what the user gives you, or search for photos and public-domain paintings. For a complex subject (several figures, a narrative scene), first paint small studies of the hard parts (a head, a hand, a fold of drapery) on a separate canvas, then the composition. A reference is a guide, not a blueprint. Open references in the app's reference panel or a separate window, never inside the painting.

## The studio rules

These are what make it painting rather than image production. They hold for the whole session.

**Only the app's hand tools make marks.** Brushes, knives, pencils, smudge/blend tools, airbrush, splatter. Not allowed: scripts, plugins or macros that generate content; fill buckets, gradients and pattern fills; filters that create or alter imagery (blur, noise, "render clouds", sharpen); AI generate/fill features; pasting or importing images into paint layers; tracing tools. A real painter tones a canvas with the biggest brush, so do that instead of a bucket fill.

**Nothing is ever deleted.** No eraser, no undo of strokes, no deleting, clearing, cutting or merging layers, no hiding or fading a layer to make work disappear, no overwriting a saved version. A real acrylic painter corrects by painting over: opaque paint covers a mistake, a glaze shifts a colour, a scumble softens an area. That's how you correct too, and it's why the work gains depth. The only undo you may use is for a non-painting slip (a misclick that moved a panel or changed a setting). If the app does something you didn't intend to the canvas, paint over it and note it in your log.

**Layers are passes of paint, stacked upward.** Each pass goes on a new layer at the top of the stack, named for what it is (`03 middle values`, `07 lights`, `11 accents`). Normal and the app's paint-like blend modes are fine; a multiply or glaze layer is the digital version of a transparent glaze. Earlier layers stay visible underneath, so the drawing gets covered by paint the way charcoal gets covered on a real canvas.

**Save like an archivist.** Save in the app's native layered format (`.kra`, `.ptg`, `.reb`, …) after every pass, as an incremental version (`painting_v01`, `_v02`, … or the app's "save incremental version"), so the whole history survives. Export a flattened PNG copy only at the end, as a copy.

## Making marks with a mouse

Computer use gives you a mouse, not a stylus, so expressiveness has to come from your choices:

- **Vary the brush, not just the position.** Change size, opacity/flow, loading and wetness often. A real painter's pressure becomes your settings.
- **Strokes follow form.** Lay strokes along the direction of the surface: around a cheek, down a tree trunk, across a wave. Mix lengths and angles. Avoid ruler-straight rows and repeated identical marks, which read instantly as mechanical.
- **Curves need several points.** If the tool offers mouse-down / move / mouse-up, use it to draw a stroke through several points. Otherwise chain short drags that overlap slightly.
- **Reload the brush.** Pick a new colour from your mixing area every few strokes, with small shifts in hue and value, the way a painter dips into slightly different parts of a pool. Flat, single-colour areas look dead.
- **Work from big to small.** Big brush first, smaller brushes only once the big shapes are right. Switching to a liner early is the most common way a painting goes stiff.
- **Zoom with intent.** Paint masses at "fit to screen" so you see the whole; zoom in only for edges and details, and zoom back out after every few strokes.
- **Don't ration strokes.** A finished realist painting has thousands of strokes, and an eye alone takes dozens. Each stroke costs you an action, which makes it tempting to cover everything with the big brush and stop early. That is the most common reason a painting stays crude. Budget the time and spend most of it at the focal point.
- **Small brushes for small things.** Eyes, fingers, lips, highlights and edges at the focal point get a small brush and a zoomed-in view. If you catch yourself painting a face with the brush you used for the background, switch.

## Measuring the drawing

Drawing errors ruin realism faster than anything else, and placing a mark exactly where you mean is hard from screenshots. The masters measured too (grids, plumb lines, cartoons transferred to the panel), so:

- Turn on the app's view-only grid or guides and use the same grid in your head on the reference. Locate key points (eye line, centre line, chin, shoulder) by grid cell.
- Compare proportions, not absolute positions: head height against width, eye spacing against eye width, the angle from ear to chin.
- Check the drawing after the drawing pass and after every pass that changes shapes. Fix errors by painting over them in the next pass.
- Grids and guides are views, never painted into the picture. Never trace or overlay the reference on the painting.

## The painting process

The style file sets the specifics. The general arc, which nearly every representational tradition shares, is:

1. **Plan.** Decide the composition (focal point, big shapes, light direction) and write a short plan in your log: subject, palette, value plan, list of intended passes.
2. **Ground.** Tone the canvas with a large brush on its own layer.
3. **Drawing.** Place the big shapes with a thin brush or pencil. Only proportion and placement, no detail.
4. **Block-in.** Cover the canvas with the main masses of value and colour. Covering it all early lets you judge every colour against its neighbours instead of against white.
5. **Building form.** Pass after pass, turn the flat masses into volumes: planes of light and shadow, half-tones, reflected light, cast shadows.
6. **Refinement.** Edges (sharp at the focal point, lost elsewhere), colour temperature shifts, texture and surface quality.
7. **Details and accents.** The smallest marks last: highlights, darkest darks, crisp lines, a few expressive flourishes. Concentrate detail where you want the eye to go.
8. **Unify and sign.** Any final glazes that tie the picture together, then a modest signature on its own layer.

There is no fixed number of layers. Add as many passes as the painting needs. As a rough guide, four passes give a sketch; a finished realist painting usually takes ten or more.

## Step back after every pass

Real painters walk back from the easel. After each layer:

1. Zoom to fit and take a screenshot.
2. Flip the view horizontally (most apps have a mirror *view* that doesn't change pixels, such as Krita's `M`). Flipped, errors in drawing and balance jump out.
3. Look at it very small (zoom far out) to judge values and composition, the digital version of squinting.
4. Run the critique checklist in your style file, plus these general questions:
   - Does the eye go where I intended? Is there one clear focal point?
   - Do the values read as three or four clear groups when small?
   - Is the light consistent in direction and colour?
   - Are edges varied: some sharp, many soft, a few lost?
   - Are there dead, flat, or mechanical-looking areas?
5. Write two or three lines in your log: what's working, what's wrong, what the next pass will fix. Then do that pass.

## When to stop

You're done when the critique comes back with nothing that would clearly improve the painting, and the style's own finishing test passes. More strokes after that add noise, and an overworked painting is the most common way to spoil a good one. If you've done four passes in a row on the same small area, step back and decide whether the painting is finished.

Then save the final incremental version, export a flattened PNG copy, sign, and show the user the result with a short artist's note: the subject, the palette, and how the painting was built (number of passes and what each one did).

## Keeping the user informed

A painting takes a long time. Set up a task list with the planned passes and tick them off as you go, so a user who steps away can see where the painting stands. Send them a screenshot after the block-in and at about the halfway point, so they can redirect early. If the app crashes or the computer can't be reached, say so plainly, and reopen the last saved version when you can. Never repaint from scratch on a new canvas to hide a problem.

## Adding styles

Each style is a self-contained file in `styles/`. To add one, copy `styles/_TEMPLATE.md`, fill in every section, and give it a clear file name (`watercolour-loose-landscape.md`, `oil-alla-prima-portrait.md`). Nothing in this file needs to change when a style is added.
