# Development

```bash
swift build
swift test
```

## CI

```
macOS: Build → Test → Package ─┐
                               ├─► CI result
Linux: Build → Test → Package ─┘
```

Runs on every pull request and push to `main`.

## Workflow

| Step | Rule |
|---|---|
| Issue | Open one first |
| Branch | `feat/home-page-clock`, `fix/dependabot-update` (no issue number) |
| Commit | `Feat:` `Fix:` `Docs:` `Test:` `CI:` `Refactor:` `Perf:` `Chore:` + `Closes #N` |
| Merge | Squash and merge when CI is green |

## Conventions

- Turkish identifiers and comments
- No third-party dependencies
- Code map: `06_Metadata/Kod-Haritasi.md`
