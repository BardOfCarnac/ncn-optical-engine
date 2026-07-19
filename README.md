# NCN Optical Engine

A standalone experimental rendering engine for the Night City News optical viewer.

## Current prototype

The first prototype demonstrates:

- a manually projected 3D chamber rendered with 2D canvas;
- a shared world-coordinate system;
- a procedural chamber lattice;
- a travelling scan wave;
- particles moving through chamber depth;
- real HTML story cards layered over the chamber.

## Run locally

Open `index.html` directly in a modern browser. No build step or dependencies are required.

## Direction

This repository is intended to become the reusable optical layer for Night City News, eventually separating:

- chamber geometry and projection;
- scene objects and environmental effects;
- foreground grid planes;
- DOM article depth mapping and clipping;
- boot-sequence state;
- device orientation and camera behaviour.

## Status

Early architecture prototype. The existing chamber/boot demo should be integrated here rather than replaced by this minimal skeleton.
