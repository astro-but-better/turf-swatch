# 🌱 turf-swatch
*A starter template for building Astro-TURF engine modules, providers, and
supporting packages.*

`turf-swatch` is the **official boilerplate repository** for projects that
integrate with the **Astro-TURF** ecosystem.
It provides a minimal, standards-compliant setup for TypeScript libraries,
including:

- modern Node tooling
- unified linting, build, and test configuration
- Volta-pinned toolchain
- working TypeScript + ESM loaders
- debugging and test harness (VS Code config included)

Use this repository as a starting point for:

- new Astro-TURF modules
- provider/validator libraries
- shared utilities
- experimental prototypes
- documentation or examples

## 🧩 Why “Swatch”?
In design, a *swatch* is a small, representative sample — a starting point.
`turf-swatch` serves the same role: a clean, reusable starting sample for new
Astro-TURF packages.

## 🚀 Features Included

### ✔ Fully configured TypeScript library
- ESM output (`ES2022`)
- declaration + source maps
- strict type checks

### ✔ Node 22 loader support
- modern `--import` loader
- `.vscode/ts-node-loader.js` for smooth test/debug experience
- native Node test runner

### ✔ Rich developer experience
- working VS Code debug configs
- separate build and test tsconfigs
- lint-staged + Prettier
- typed ESLint rules

### ✔ Deterministic toolchain
Pinned Node + npm versions via **Volta**:

```json
"volta": {
  "node": "22.21.1",
  "npm": "10.9.4"
}
```

Every contributor uses the same versions automatically.

## 📦 Getting Started

Clone the repo:

```bash
git clone https://github.com/astro-but-better/turf-swatch
cd turf-swatch
```

Install tools via Volta (recommended):

```bash
volta install node npm
```

Install dependencies:

```bash
npm install
```

Run tests:

```bash
npm test
```

Build:

```bash
npm run build
```

## 📚 Project Structure

```
turf-swatch/
├── .vscode/
│   ├── launch.json
│   ├── settings.json
│   └── ts-node-loader.js
├── .devcontainer/
│   └── devcontainer.json
├── .github/
│   └── workflows/
│       └── ci.yml
├── container/
│   └── node/
│       └── Containerfile
├── .husky/
│   └── pre-commit
├── src/
│   └── index.ts
├── test/
│   └── index.test.ts
├── .envrc
├── .env
├── .env.local.template
├── .eslintignore
├── .eslintrc.cjs
├── .gitignore
├── LICENSE
├── Makefile
├── Makefile.container
├── package.json
├── package-lock.json
├── .prettierignore
├── .prettierrc
├── README.md
├── tsconfig.json
└── tsconfig.test.json
```

## 🧪 Debugging

Debug TypeScript:

- Run **Debug TS (ts-node/esm)** from VS Code's Run panel.

Debug tests (`node --test`):

- Run **Debug Tests (Node --test)**.

Both configurations are fully wired for devcontainers + Podman.

## 🔧 Development TODOs

### @TODO — Volta-based Container Image
A Volta-enabled devcontainer/Dockerfile is planned
so contributors can develop inside a perfectly reproducible environment without
tooling drift.

This will include:

- Volta installation during build
- auto-reading versions from package.json
- VS Code remote container configuration
- proper PATH wiring and user permissions

## 🤝 Contributing

`turf-swatch` is part of the Astro-TURF ecosystem.
Contributions are welcome, especially around:

- improving developer onboarding
- adding examples
- expanding test harness patterns
- integrating with emerging Astro-TURF modules

## 📄 License

Apache 2.0 — same as the rest of Astro-TURF.
