# Vite+TypeScript+Pixi.js Template

A minimal, configured and working template ready to use for using Vite, TypeScript and Pixi.js together.

## Getting Started

### What is this?

A starter template that combines [Vite](https://vite.dev/), [TypeScript](https://www.typescriptlang.org/) and [PixiJS](https://pixijs.com/) (v8), so you can skip the setup and start building immediately. It comes pre-configured with:

- **Vite** as the dev server and bundler, with hot module replacement and an `esnext` build target
- **TypeScript** in strict mode — `tsc` type-checks the code as part of every build
- **PixiJS 8** with a working example scene in `src/main.ts`: a spinning bunny rendered on a canvas

Use it as the foundation for 2D games, interactive visualizations, or any WebGL/canvas application: clone it, replace the example scene with your own, and keep the tooling.

### How to start development with this template?

**Prerequisites:** [Node.js](https://nodejs.org/) (v18 or newer) with npm.

```bash
# 1. Clone the repository
git clone https://github.com/bencevarga666/vite-typescript-pixijs-template.git
cd vite-typescript-pixijs-template

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open the URL printed in the terminal (http://localhost:5173 by default). You should see the spinning PixiJS bunny. Edit `src/main.ts` and the browser updates automatically thanks to hot module replacement.

#### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot module replacement |
| `npm run build` | Type-check with `tsc`, then build the production bundle into `dist/` |
| `npm run preview` | Serve the production build locally for testing |

#### Project structure

```
├── index.html          # Entry point; loads /src/main.ts
├── src/
│   ├── main.ts         # PixiJS application: the spinning bunny example
│   └── vite-env.d.ts   # Vite type references
├── vite.config.ts      # Vite configuration (esnext build target)
└── tsconfig.json       # Strict TypeScript configuration
```

Start by editing `src/main.ts` — the [PixiJS documentation](https://pixijs.com/) covers everything you can build with the engine.
