# Customization Guide

## Quick Tweaks

Most common changes live near the top of the inline script and CSS in `index.html`.

## Behavior Settings

- `GRID_SIZE`: changes the board dimensions
- `TURN_DELAY_MS`: changes how quickly each turn advances
- `CAT_TIE_BREAK_DIRECTIONS`: changes Tom's tie-break preference when multiple moves are equally good

## Visual Settings

The main theme variables live in the `:root` CSS block.

- `--bg-top` and `--bg-bottom`: page background
- `--panel`: main card background
- `--cell-light` and `--cell-dark`: board cell colors
- `--cat-cell`, `--mouse-cell`, `--caught-cell`: state colors for Tom, Jerry, and the caught state

## Copy and Branding

Text updates are concentrated in these areas:

- The document `<title>` and metadata in the `<head>`
- The hero eyebrow, heading, and subtitle
- The info panel content
- The status messages in the script
- The legend and documentation link text

## Documentation Links

The live page links to `docs/index.html` from a documentation bar near the bottom of `index.html`. If you move or rename the docs hub, update that link so the deployed Vercel site still has a working documentation entry point.

## Linked Documentation

- [Back to docs hub](index.html)
- [Architecture notes](architecture.md)
- [Vercel deployment guide](vercel-deployment.md)
