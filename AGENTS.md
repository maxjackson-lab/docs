## Cursor Cloud specific instructions

This is a **Mintlify documentation starter kit** — a static docs site with no backend, no database, and no `package.json`. The only runtime dependency is the Mintlify CLI (`mint`), installed globally via npm.

### Running the dev server

```bash
mint dev            # serves on http://localhost:3000
mint dev --port N   # use a custom port
```

See `README.md` for the full development workflow.

### Useful commands

- `mint broken-links` — checks for broken internal links across all MDX files
- `mint update` — updates the CLI to the latest version (run if the dev server behaves unexpectedly)

### Caveats

- The `mint dev` process downloads and caches framework files into `~/.mintlify` on first run. If the dev server fails to start after a clean environment, deleting `~/.mintlify` and re-running `mint dev` usually resolves it.
- There is no linter or test suite in this repo. The closest equivalent is `mint broken-links` for content validation.
- The OpenAPI spec at `api-reference/openapi.json` is a sample pointing to `http://sandbox.mintlify.com`; it has no local backend.
