# Architecture Notes

## Purpose

This document explains how the Tom and Jerry chase is structured in `index.html`.

## Core Runtime Model

- The board is rendered as a CSS grid.
- The active chase state lives in a small in-memory `state` object.
- A timed loop advances the chase with `setTimeout`.
- The page re-renders the full board after each turn.

## State Shape

The script keeps these values in memory:

- `cat`: Tom's current row and column
- `mouse`: Jerry's current row and column
- `turnCount`: number of completed turns
- `isRunning`: whether the chase is active
- `timerHandle`: the current scheduled timeout

The internal variable names still use `cat` and `mouse` for code simplicity, even though the UI is branded as Tom and Jerry.

## Turn Sequence

1. Increment the turn counter.
2. Move Jerry to one random valid orthogonal neighbor.
3. Check whether Jerry landed on Tom.
4. Move Tom to the valid orthogonal neighbor with the lowest Manhattan distance to Jerry.
5. Check whether Tom landed on Jerry.
6. Re-render the board and schedule the next turn.

## Greedy Chase Rule

Tom evaluates the valid neighboring cells in this order:

1. Up
2. Left
3. Right
4. Down

If multiple moves produce the same Manhattan distance, the first one in that order wins. That creates a deterministic tie-break without adding extra complexity.

## Rendering Notes

- Empty cells are rendered as alternating light and dark squares.
- Tom's cell shows `🐱`.
- Jerry's cell shows `🐭`.
- When Tom catches Jerry, the caught cell keeps Tom visible and the status text communicates the result.

## Linked Documentation

- [Back to docs hub](index.html)
- [Customization guide](customization.md)
- [Vercel deployment guide](vercel-deployment.md)
