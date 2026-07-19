# NCN Optical Engine

A standalone experimental rendering layer for the Night City News optical viewer.

## Current prototype

The current page is deliberately static. It tests how the pieces fit together before any boot sequence or chamber motion is introduced.

It demonstrates:

- one manually projected chamber rendered across background and foreground 2D canvases;
- a single projection model shared by lattice geometry and DOM clipping;
- one ordinary HTML story split into four optical planes;
- separate planes for frame, priority rail, metadata/tags and headline;
- lattice lines rendered both behind and in front of the DOM article;
- live controls for focal length, near depth, room depth, plane spacing and chamber width;
- switches for DOM clipping and the foreground lattice.

## Run locally

Open `index.html` directly in a modern browser. There are no dependencies or build steps.

## Present architectural rule

The JavaScript projection is authoritative. CSS supplies appearance, but chamber depth and projected openings come from the same geometry used by the canvases.

The engine should accept ordinary existing DOM rather than requiring Night City News to be rebuilt around a special rendering framework.

## Next questions

This prototype is intended to help answer:

1. Does the layered article remain readable while feeling physically embedded in the chamber?
2. How much plane spacing is perceptible without making the interface look fragmented?
3. Where should foreground lattice slices pass over article components?
4. Can the clipping method survive responsive layouts and scrolling?
5. Which parts of the current AristCage implementation should become reusable engine modules?

Boot animation, weather, device orientation and moving scene objects are intentionally deferred until the static integration is convincing.
