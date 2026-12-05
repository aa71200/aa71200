# Verification & Quality Notes

Public repositories in this profile include automated checks (GitHub Actions CI) and synthetic test fixtures so reviewers can verify behavior locally without external credentials.

- **TypeScript / React projects** (`stripe-webhook-order-sync`, `react-cart-form-kit`): verified with `tsc --noEmit` and `vitest`.
- **PHP / WordPress projects**: verified against WordPress Coding Standards (`phpcs`), static analysis (`phpstan`), and unit/integration suites (`phpunit`, plus Playwright E2E where applicable).

See each repository's README and `.github/workflows` for exact commands and supported runtime versions.
