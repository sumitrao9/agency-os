# Contributing to Agency OS

Agency OS is an Electron + SQLite desktop app for working extension-scraped leads, with a localhost connector and offline sync queue. Deterministic rule engine — no AI. We welcome contributions that improve the rule engine, email templates, and persistence.

## How to contribute

1. **Fork** the repo and create a branch: `git checkout -b feature/your-feature`
2. **Run locally:**
   ```bash
   npm install
   npm start
   ```
3. **Test:**
   ```bash
   npm run typecheck
   npm run lint
   npm test
   ```
4. **Commit** conventionally: `feat:`, `fix:`, `docs:`, `test:`
5. **Open a PR** linking the issue.

## Good first issues

Labels: `good first issue`, `help wanted`. Comment before starting.

## Rules

- Rule engine stays deterministic (no AI in priority/scoring).
- No committed secrets; use local app config only.
- Authorized use only.

## License

See LICENSE (personal use, attribution required).
