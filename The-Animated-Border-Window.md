# The Animated Border window

The window where you build a ring and put it on tokens.

## Opening it

**Token Controls button** (ring icon) opens the **Animated Border** window for the selected tokens.

**Open it for a character**, wherever you are working with it:

- **Character sheet:** *Animated token ring* in the sheet's header controls menu (the **⋮** button), or a **Ring** header button on older-style sheets
- **Actors sidebar:** right-click an actor → *Animated token ring*
- **Token HUD:** the ring button in the left column (for that token and any other selected tokens)

Opened for a character, the window works on that character's tokens on the current scene and its prototype token (so a character with no token placed yet still gets its ring). *Use selected tokens instead* switches back to the canvas selection.

The window always opens with the ring saved on the token (or character) it was opened for, whether the GM or the owner opens it.

**Players** can give rings to tokens they own (a world setting lets the GM turn this off; see [Settings](Settings)).

If another animated token border / ring module is active and adds its own Token Controls button, that button is moved into this window, so both share one place in the toolbar.

## Picking designs

Pick a category (General, Classes, Species, Backgrounds or Custom for your own image) from a dropdown, then a layer's design from the buttons for that category. There are 63 designs, each with several styles; all of them are listed in [Designs and Styles](Designs-and-Styles).

A **live preview** of the ring shows around your selected token.

## Layers

**Layers: combine effects into one ring.** Stack up to 20 layers, for example Swirling Flame + Hellforged Chains + Embers. Each layer has its own design, style, fine-tuning and effects; reorder, duplicate or remove them.

- **Fine-tuning**, per layer: size, speed, opacity, number of particles and an optional colour of your own.
- **Effects for every layer:** *Glow* (a soft halo in the layer's own colours), *Pulse* (breathes in and out), *Rainbow* (cycles through all colours) and *Spin* (turns the whole layer either way).

## Your own image as an effect

**Your own image as an effect.** Pick *Your image*, then **Browse** to an image or **Upload** a PNG (it goes into `worlds/<your world>/dxcufgbs-lively-tokens/`). Choose how it moves (centred, turning, circling, drifting, rising, fluttering, puffs, swirling in), its size and how many, and its colour:

- *Original colours*, *Tint* (multiply by a colour), *Recolour* (keep the light and shade, paint it in one colour) or *Shift hue*
- optionally *Glow like light* (additive blending)

Uploading needs Foundry's *Upload New Files* permission; players without it can still pick an image that is already on the server, or type its path or URL.

## Applying the ring

- Apply to or remove from all selected tokens, or copy a ring from a token.
- Optionally also store it on the actor's prototype token, so new tokens of that actor get it too. A token linked to its character always stores it there, so the character keeps its ring on every scene.

## On the canvas

- **Auto-scaling:** rings grow with the token's size (Medium, Large, Huge, ...), particles too.
- Rings are part of the token on the canvas, so they follow movement, visibility and elevation instantly: no drift, no lag.

## Saving, sharing and moving rings

- **Saved effects:** save the whole stack under a name and load it again later. Saved effects belong to your user, so they follow you to any computer.
- **Export / import:** **Export to file** saves the ring in the editor as a single `.lively-ring.json` file, with every image of your own packed inside it.
- **Import from file** in any other world or Foundry adds those images to that world (in `worlds/<world>/dxcufgbs-lively-tokens/imported/`, each image only once), loads the ring into the editor and adds it to your saved effects. Importing images needs permission to upload files; otherwise ask the GM to import it.
- PNG, WebP, JPEG, GIF and AVIF images are packed; SVG images and web addresses that don't allow it are kept as links only.

The file format is described on the [API](API#exported-files) page.
