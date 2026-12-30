# react-loc-analyzer

CLI that counts lines of code, comments, and blank lines across React and TypeScript projects, broken down by file extension.

[![npm](https://img.shields.io/npm/v/react-loc-analyzer)](https://www.npmjs.com/package/react-loc-analyzer)
[![License: MIT](https://img.shields.io/npm/l/react-loc-analyzer)](https://github.com/amir-valizadeh/react-loc-analyzer/blob/main/LICENSE)

## Quick start

```bash
npx react-loc-analyzer
npx react-loc-analyzer ./apps/web --exclude .cache,public,static
npx react-loc-analyzer --include .vue,.svelte
```

To install globally (`package.json` exposes the `react-loc` binary):

```bash
npm install -g react-loc-analyzer
react-loc ./apps/web
```

Example terminal output:

```text
Project Summary:
┌───────────────┬────────────┐
│    Metric     │   Value    │
├───────────────┼────────────┤
│ Total Files   │      156   │
│ Total Lines   │   15,234   │
│ Code Lines    │   12,845   │
│ Comment Lines │    1,523   │
│ Empty Lines   │      866   │
└───────────────┴────────────┘

Files by Type:
┌────────────┬───────┬─────────────┬────────────┬───────────────┬─────────────┬───────────────┐
│ Extension  │ Files │ Total Lines │ Code Lines │ Comment Lines │ Empty Lines │ % of Codebase │
├────────────┼───────┼─────────────┼────────────┼───────────────┼─────────────┼───────────────┤
│ .tsx       │    87 │      8,456  │     7,234  │          812  │        410  │        56.3%  │
│ .scss      │    34 │      3,234  │     2,845  │          214  │        175  │        22.1%  │
│ .jsx       │    23 │      2,456  │     1,923  │          342  │        191  │        15.0%  │
└────────────┴───────┴─────────────┴────────────┴───────────────┴─────────────┴───────────────┘
```

## CLI options

Usage: `npx react-loc-analyzer [directory] [options]` (or `react-loc [directory] [options]`; `directory` defaults to `.`).

| Flag | Description |
| :--- | :--- |
| `-e, --exclude <patterns>` | Additional comma-separated directory names to skip |
| `-i, --include <extensions>` | Additional comma-separated file extensions to analyze (e.g. `.vue,.svelte`) |
| `--no-color` | Disable colored output |
| `-V, --version` | Output version number |
| `-h, --help` | Display help for command |

## Defaults

- **Included extensions:** `.js`, `.jsx`, `.ts`, `.tsx`, `.css`, `.scss`, `.sass`, `.html`, `.json`
- **Ignored directories:** `node_modules`, `build`, `dist`, `.git`, `coverage`, `.next`, `out`

## Programmatic API

```js
import { analyzeProject, countLines } from 'react-loc-analyzer';

const stats = await analyzeProject('.', {
  excludePatterns: ['storybook-static'],
  additionalExtensions: ['.mdx'],
});
```

## License

[MIT](https://github.com/amir-valizadeh/react-loc-analyzer/blob/main/LICENSE)
