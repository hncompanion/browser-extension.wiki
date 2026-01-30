How to release the extension

1. Update version number in wxt.config.ts
2. Run commands
```
| `pnpm run zip` | Production build for Chrome |
| `pnpm run zip:firefox` | Production build for Firefox |
```
3. Tag the release
4. Upload the output of the zip commands above.