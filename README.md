# @jakkelab-aec/jakke-graphics-ts

**jakke-graphics-ts** is a TypeScript library for advanced geometric and vector computations, designed for 2D and 3D graphics applications. It provides efficient algorithms and utilities for collision detection, line and polyline evaluation, bounding box calculations, and more.

## Features

- BVH (Bounding Volume Hierarchy) tree structures for fast spatial queries
- Collision detection utilities for lines, triangles, and bounding boxes
- Comprehensive vector math functions (addition, subtraction, dot/cross product, normalization, rotation, scaling)
- Polyline and line evaluation tools for geometric analysis
- Type definitions for common geometric primitives (Line, Polyline, Triangle, BoundingBox, Vertex)

## Documentation

Full API documentation is available in the `docs/` folder. Explore classes, functions, and types for detailed usage and examples.
Or visit https://jakkelab-aec.github.io/jakke-graphics-ts

## Installation

Add the following scope mapping to the consuming project's `.npmrc`:

```ini
@jakkelab-aec:registry=https://npm.pkg.github.com
```

After authenticating to GitHub Packages, install the scoped package:

```bash
npm install @jakkelab-aec/jakke-graphics-ts
```

Releases are published to GitHub Packages with `npm run publish:github`.
