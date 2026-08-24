---
name: wireframe-visual-language
description: Give interactive low-fidelity wireframes a disciplined black-and-white visual language derived from supplied screenshots, product screens, or flows without copying them pixel for pixel.
---

# Wireframe Visual Language

## Purpose

A low-fidelity wireframe should look deliberate, coherent, and recognisably related to the product without becoming final UI. Use this reference to construct the artifact after the solution coverage, content hierarchy, and interaction surfaces are agreed.

This is a wireframe construction contract, not a design-system specification or post-development design QC process.

## Source priority

Source inspection is mandatory whenever the user supplies screenshots, product screens, or a flow. Open every relevant frame with the available image or board viewing tool. Do not begin construction until a concrete source-language extraction is visible in the response and confirmed through `wireframe-preflight.md`; generic statements such as “preserve the product style” do not satisfy this gate.

Use visual sources in this order:

1. screenshots, product screens, or flows supplied by the user;
2. patterns repeated across their relevant frames;
3. familiar platform conventions;
4. the default neutral wireframe language in this file.

Do not search for or infer a complete design system from a single screen. Do not claim pixel-perfect, token-level, or component-level accuracy.

## Translate the product into black and white

When screenshots, product screens, or flows are supplied, inspect every relevant frame and carry forward the repeated visual language:

- information density;
- layout rhythm and screen padding;
- navigation placement;
- component proportions;
- card and container shapes;
- corner-radius character;
- content grouping;
- typography hierarchy;
- placement of primary and secondary actions;
- icon style and sizing;
- bottom-sheet, dialog, and disclosure behavior;
- familiar interaction patterns.

Translate those qualities into black, white, and neutral greys. Aim for product-family resemblance, not visual reproduction. Treat a flow as evidence of both visual language and cross-screen continuity; do not copy its board layout as interface structure.

Do not copy:

- brand colors, gradients, or decorative color systems;
- final fonts or exact type tokens;
- decorative illustrations, photography, or artwork;
- shadows, effects, or ornamental treatments;
- exact component tokens or pixel measurements;
- production styling or design-system code.

If a supplied pattern would reduce clarity, accessibility, or comprehension in the wireframe, preserve the familiar behavior where possible and note the structural deviation. Do not silently reproduce a weak pattern.

## Grayscale translation

| Product treatment | Wireframe treatment |
| --- | --- |
| Primary brand color | Black or near-black |
| Secondary brand color | Mid grey |
| Light brand surface | Light grey |
| Brand-colored primary action | Black fill with white label |
| Selected state | Black fill with white content |
| Unselected state | White fill with grey border |
| Colored status | Label, icon, shape, and contrast without relying on color |
| Decorative illustration | Omit or use a simple neutral placeholder only when structurally necessary |

Use a restrained palette:

- canvas: white;
- primary ink: near-black;
- secondary text: dark or mid grey with readable contrast;
- borders: light to mid grey;
- grouped surfaces: very light grey;
- selected controls and primary actions: near-black with white content.

Do not introduce brand or accent colors to make the artifact feel finished.

## Default construction system

Use the product reference to adjust character while keeping these defaults disciplined:

- mobile viewport: `360 × 800px` unless another device is explicitly in scope;
- spacing: an `8px` base rhythm, with `4px` only for tightly related details;
- screen padding: `16px` by default;
- primary action height: `48px`;
- compact controls: at least `40–44px` where interaction is required;
- page title: `20–22px`, semibold;
- section heading: `16–18px`, medium or semibold;
- body: `14–16px`, regular;
- helper or caption: `12px`, regular;
- card and container radius: `12–16px`, adjusted only to reflect the supplied product's general character;
- icons: [Hugeicons Stroke Rounded](https://hugeicons.com/icons/stroke-rounded), normally `20–24px`, with consistent stroke weight;
- primary action: black fill, white label;
- secondary action: white fill, grey border, near-black label.

Precise spacing and alignment are required. Pixel-perfect reproduction of the supplied screen is not.

## Artifact presentation

Keep the wireframe itself as the visual focus:

- place the screen-state switcher outside the device frame;
- show one active phone screen at a time unless side-by-side comparison is the explicit purpose;
- center the device frame on the canvas;
- keep the device fully visible at the intended review size;
- use clear selected and unselected switcher states;
- preserve the product's relevant entry or parent context instead of presenting only isolated screens;
- keep design reasoning in a separate notes view, collapsible panel, or secondary tab.

Do not place a permanent explanation panel beside the phone when it competes with the wireframe. Notes may explain the user moment, hierarchy, assumptions, and open decisions, but the product experience remains primary.

## Interaction and motion

Wire the actions necessary to explain the flow. Use simple motion only when it clarifies a state change, overlay, progress change, system response, or recovery. Keep timing restrained and avoid decorative or brand-expressive animation.

## Wireframe craft check

Before delivery, inspect the rendered artifact itself and revise it when needed:

- Is the phone or active screen the main visual focus?
- Is the complete device visible without accidental cropping?
- Are spacing, alignment, grouping, and proportions consistent?
- Is hierarchy clear without brand color?
- Are primary and secondary actions visually distinct?
- Are icons consistent in family, size, and stroke?
- Are selected and unselected states immediately understandable?
- Does supporting explanation compete with the product experience?
- Does the wireframe reflect the supplied screenshots, product screens, or flow's visual character in grayscale?
- Was the mandatory source-language extraction completed before construction began?
- Does the extraction name the inspected sources and at least three details that could only have come from them?
- Does it remain visibly low fidelity and avoid claims of pixel-perfect accuracy?

This is a self-check of the artifact being created, not design QC of developed software.
