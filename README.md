# gh-actions-toolkit

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/gh-actions-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/gh-actions-toolkit/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Custom GitHub Action for automated SemVer version bumping and Conventional Commits changelog generation (`action.yml` -> `dist/index.js`).

## Highlights

- **Focused TypeScript codebase** — structured around `action.yml`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
action.yml
package-lock.json
package.json
src/ (changelog.ts, main.ts, semver.ts)
tests/ (toolkit.test.js)
tsconfig.json
```

## Quick start

```bash
npm install
npm run build
```

## Testing

```bash
npm test
```

## License

[MIT](LICENSE)
