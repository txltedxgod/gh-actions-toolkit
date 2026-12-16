# gh-actions-toolkit

[English](README.md) · [Українська](README.uk.md)

Кастомний GitHub Action для автоматичного розрахунку SemVer-версії та генерації changelog на основі Conventional Commits (`action.yml` -> `dist/index.js`).

---

## Вхідні та вихідні параметри

| Вхідний параметр | За замовчуванням | Опис |
| :--- | :--- | :--- |
| `github-token` | *обов'язково* | Токен GitHub (`${{ secrets.GITHUB_TOKEN }}`) |
| `tag-prefix` | `v` | Префікс для згенерованих тегів релізу |
| `default-bump` | `patch` | Запасний тип оновлення (`patch`, `minor`, `major`, `none`) |

Вихідні параметри: `version`, `tag`, `changelog`.

## Використання

```yaml
- name: Calculate Next Version & Changelog
  id: semver
  uses: txltedxgod/gh-actions-toolkit@main
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    tag-prefix: v
    default-bump: patch

- name: Print Results
  run: |
    echo "Tag: ${{ steps.semver.outputs.tag }}"
    echo "${{ steps.semver.outputs.changelog }}"
```

## Розробка та тестування

```bash
npm install
npm test
npm run bundle
```

## Ліцензія

[MIT](LICENSE)
