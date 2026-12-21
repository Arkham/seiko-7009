# A working Seiko 7009 mechanical watch in Elm and CAD

Since I read https://ciechanow.ski/mechanical-watch I've always dreamt to build a working mechanical movement from scratch. And since the advent of smart language models, I've tried every six months or so to build one. And so far, I've always horribly failed. But this time I made a lot of good progress by instructing the agent to use https://replicad.xyz as a way to verify the design so that it's physically plausible.

Here's how it works:

- Elm defines the parts and their motion.
- Open CASCADE, via Replicad’s WebAssembly bindings, checks how the parts fit together.
- Three.js renders the movement, and Vite serves the app.

## Run locally

**With npm** (Node.js 22.13 or newer):

```sh
npm ci
npm run dev
```

**With Nix** (flakes enabled): `flake.nix` provides Node.js, Elm, and a preloaded Elm package cache.

```sh
nix develop
npm ci
npm run dev
```

Open Vite’s URL in a WebGL 2 browser. The manual and reference photos are included. After editing Elm, run `npm run elm` to recompile. CAD changes can take several minutes to verify.

## Other stuff

[Contributing](CONTRIBUTING.md) · [Credits](CREDITS.md) · [MIT License](LICENSE)
