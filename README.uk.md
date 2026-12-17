# gh-actions-toolkit

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/gh-actions-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/gh-actions-toolkit/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Кастомний GitHub Action для автоматичного розрахунку SemVer-версії та генерації changelog на основі Conventional Commits (`action.yml` -> `dist/index.js`).

## Ключові особливості

- **Чітка структура на TypeScript** — основні компоненти зосереджені в `action.yml`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
action.yml
package-lock.json
package.json
src/ (changelog.ts, main.ts, semver.ts)
tests/ (toolkit.test.js)
tsconfig.json
```

## Швидкий старт

```bash
npm install
npm run build
```

## Тестування

```bash
npm test
```

## Ліцензія

[MIT](LICENSE)
