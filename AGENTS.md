# Repository Guidelines

## Project Structure & Module Organization
- This repository is currently a blank slate; add application code under a top-level `src/` (or `packages/<name>/src/`) tree and keep shared assets in `assets/` or `public/`. Tests should live beside their targets (e.g., `src/foo.test.js`) or under a `tests/` folder.
- Keep configuration files (lint, formatter, CI) at the root so every contributor sees the global setup immediately.
- If you introduce a service or worker, treat each as a discrete module with clearly named directories (`auth-service/`, `worker/email/`). Update documentation when new roots appear.

## Build, Test, and Development Commands
- `npm run build` – add this once a build tool (webpack, esbuild, etc.) is configured; it should emit deployable artifacts to `dist/` or `build/`.
- `npm test` – wire this to your test runner (Jest, Vitest, etc.) so it checks all existing specs.
- `npm run lint` – invoke the chosen lint/formatter (ESLint, Stylelint, etc.) to enforce the coding style described below.
- `npm run dev` – if you build an interactive app, use this to launch the local dev server and watch for file changes.

## Coding Style & Naming Conventions
- Prefer 2-space indentation for JavaScript/TypeScript, and keep files UTF-8 with Unix line endings. Keep function names camelCase, components PascalCase, and constants UPPER_SNAKE_CASE.
- Align naming with the feature domain: `authService/`, `user-store.ts`, `useFetchUser.ts`.
- Run `npm run lint` before committing; configure ESLint/Prettier (or equivalent) so formatting is automatic.

## Testing Guidelines
- Adopt a unit/integration testing stack such as Jest + Testing Library. Use descriptive test names (e.g., `it('renders the login button when the user is unauthenticated')`).
- Group related tests by directory and keep fixtures under `tests/fixtures/` or alongside modules.
- Update coverage thresholds in `package.json` once there is enough code, and rerun `npm test -- --coverage` locally before merging.

## Commit & Pull Request Guidelines
- Follow the Conventional Commits style (`feat:`, `fix:`, `docs:`, `chore:`) to keep history machine-readable.
- PRs should include a clear summary, testing steps, and link any related issue number (e.g., “Fixes #123”). Add screenshots or recordings when UI changes are part of the diff.
- Mention the testing command(s) you ran and any manual verifications before requesting review.

## Additional Notes
- Use descriptive branch names that reference the ticket or feature (e.g., `feature/login-block` or `bugfix/403-on-profile`).
- If you add third-party secrets/config, document where they live (`.env.example`, Vault path) and avoid committing real secrets.
