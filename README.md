# Frogger Game

[![CI](https://github.com/adrianeyre/frogger/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/frogger/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/frogger/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/frogger)
[![Release](https://github.com/adrianeyre/frogger/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/frogger/actions/workflows/release.yml)
[![Pages](https://github.com/adrianeyre/frogger/actions/workflows/pages.yml/badge.svg?branch=master)](https://github.com/adrianeyre/frogger/actions/workflows/pages.yml)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/frogger?sort=semver)](https://github.com/adrianeyre/frogger/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React, SCSS, Vite

A remake of the classic game Frogger where you have to navigate the frog safely through the traffic, over the river to reach your home. This a web based application that is mobile device friendly and adapts its size accordingly.

## Index

- [Installation and Run](#Install)
- [Scripts](#Scripts)
- [Continuous integration](#CI)
- [Screen Shots](#Shots)
- [Play Frogger](#Frogger)

## <a name="Install">Installation and Run</a>

Node **26** or newer and pnpm **12** or newer are required.

- To clone the repo and run the game

```shell
$ git clone https://github.com/adrianeyre/frogger
$ cd frogger
$ pnpm install
$ pnpm start
```

## <a name="Scripts">Scripts</a>

| Script               | What it does                                                |
| -------------------- | ----------------------------------------------------------- |
| `pnpm start`         | Runs the Vite dev server on http://localhost:3000           |
| `pnpm build`         | Typechecks, then builds the production site into `dist-web` |
| `pnpm preview`       | Serves the built site locally                               |
| `pnpm test`          | Runs the Vitest suite once                                  |
| `pnpm test:watch`    | Runs the Vitest suite in watch mode                         |
| `pnpm test:coverage` | Runs the suite and reports coverage                         |
| `pnpm typecheck`     | `tsc --noEmit` (TypeScript 7)                               |
| `pnpm lint`          | ESLint over the whole repo                                  |
| `pnpm format`        | Formats with Prettier                                       |
| `pnpm format:check`  | Fails if anything is unformatted (what CI runs)             |

## <a name="CI">Continuous integration</a>

- **CI** (`.github/workflows/ci.yml`) runs on every pull request and push to `master`. Format, lint, typecheck, test (with coverage sent to Codecov) and build are separate jobs that run side by side; `CI passed` needs them all, so it is the one check to require.
- **Release** (`.github/workflows/release.yml`) and **Pages** (`.github/workflows/pages.yml`) start when CI passes on `master`, and run side by side: semantic-release tags and publishes the release, and the game is built and deployed to GitHub Pages.

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/frogger/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/frogger/master/src/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/frogger/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/frogger/master/src/images/screenshot2.png 'Game View')

## <a name="Play">Play Frogger</a>

- [Frogger](https://adrianeyre.github.io/frogger/) — published to GitHub Pages by the Pages workflow on every merge to `master` that passes CI.
