# gh-actions-toolkit

[English](README.md) · [Українська](README.uk.md)

Custom GitHub Action for automated SemVer version bumping and Conventional Commits changelog generation (`action.yml` -> `dist/index.js`).

---

## Inputs & Outputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `github-token` | *required* | GitHub token (`${{ secrets.GITHUB_TOKEN }}`) |
| `tag-prefix` | `v` | Prefix added to generated release tags |
| `default-bump` | `patch` | Fallback bump (`patch`, `minor`, `major`, `none`) when no conventional commits match |

Outputs: `version`, `tag`, `changelog`.

## Usage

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

## Development & Testing

```bash
npm install
npm test
npm run bundle
```

## License

[MIT](LICENSE)
