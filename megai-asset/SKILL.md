---
name: megai-asset
description: Use when a request is mainly about preparing, converting, checking, or packaging small image assets such as logos, icons, cutouts, and favicons across SVG, PNG, JPG, WebP, and ICO formats.
---

# MegAI Asset

Use this skill when the main job is image asset handling rather than broader
visual direction.

This skill is for format choice, conversion flow, transparency review, and
delivery readiness for small brand and product assets.

## Ownership

This skill owns:

- choosing the best source format before export work
- preparing image assets for reuse across formats
- converting between common delivery formats
- checking whether transparency is real and usable
- packaging favicon-ready assets
- keeping exports clean, simple, and easy to hand off

This skill does not own:

- brand strategy
- logo ideation from scratch
- broader page design
- product screen design
- implementation inside a product

## Workflow

Work through these steps in order:

1. identify the asset type and requested output
2. choose the source format that should lead the workflow
3. review whether the current asset is clean enough to convert
4. create the needed exports
5. review the final files before delivery

Do not jump straight into export until the source format makes sense.

## Step 1: Identify The Request

Start by naming both:

- the asset type
- the requested conversion or delivery format

Common asset types:

- logo
- logo icon
- favicon
- transparent cutout
- badge
- illustration
- app icon

Common output requests:

- SVG to PNG
- PNG to SVG
- PNG to ICO
- SVG to ICO
- JPG to PNG
- PNG to WebP
- WebP to PNG

If multiple outputs are requested, choose one source asset first and treat the
rest as exports.

## Step 2: Choose The Source Format

Read [source-format-choice](references/source-format-choice.md) before
converting.

Default rules:

- use SVG for clean, simple, shape-based assets
- use PNG for transparent assets and soft-edged artwork
- use JPG only for photo-style artwork without transparency needs
- use WebP when the goal is lighter delivery for web use
- never use ICO as the main source format

If a detailed logo becomes unreadable at small size, create a simplified small
version instead of shrinking the full mark blindly.

## Step 3: Review The Current Asset

Before converting, check whether the asset is actually suitable for the job.

Use these review questions:

- Is the background truly removable or already clean?
- Is the asset simple enough to stay clean after conversion?
- Will thin details disappear at small sizes?
- Is the file already in the best source format?
- Will this export still look good on light and dark surfaces?

Read only the reference that matches the situation:

- [transparency-review](references/transparency-review.md)
- [vector-conversion-check](references/vector-conversion-check.md)
- [favicon-readiness](references/favicon-readiness.md)

## Step 4: Create The Exports

Typical delivery paths:

- use SVG as the source for crisp PNG exports
- use PNG as the source for ICO when transparency is already correct
- convert JPG to PNG only when a non-photo export path is needed
- avoid turning detailed raster artwork into SVG unless the shapes are very
  simple

If the request needs several outputs, keep them grouped around one reviewed
source asset.

## Step 5: Final Review

Before treating the asset as done, confirm:

- the chosen source format still makes sense
- transparency is real, not just visually simulated
- exported files have usable spacing and clean edges
- small-size outputs remain readable
- favicon files still work at actual tiny size

If the small version fails, simplify the design rather than pretending the
export is good enough.

## Hard Rules

- Never treat ICO as the main source file.
- Never assume a fake checkerboard means real transparency.
- Never force a detailed raster image into SVG just because SVG sounds better.
- Never shrink a full logo into a favicon without checking legibility.
- Always prefer a simpler small-size version when needed.

## Draft Notes

This draft version is being prepared in this repository first.

The `scripts/` folder is reserved for future helper files after the workflow is
reviewed and approved.

## References

Read these only when needed:

- [source-format-choice](references/source-format-choice.md): how to decide the
  best starting format
- [transparency-review](references/transparency-review.md): how to judge if a
  transparent export is actually clean
- [vector-conversion-check](references/vector-conversion-check.md): when a
  raster asset should or should not become SVG
- [favicon-readiness](references/favicon-readiness.md): how to judge whether a
  logo or icon will survive at favicon size
