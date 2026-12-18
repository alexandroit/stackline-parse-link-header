# Changelog

## 1.0.5 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.4 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0 - 2026-08-27

- Preserve the `parse-link-header@2.0.0` callable CommonJS contract.
- Add native ESM default and named exports.
- Add first-party declarations compatible with TypeScript 3.9 and current.
- Remove all runtime dependencies and Node.js core-module requirements.
- Load safely in Angular, Vite, Rollup, Webpack 5, and browser bundles without
  a `process` global or Node polyfills.
- Add per-call length options while retaining historical environment controls.
- Preserve the upstream CVE-2021-23490 length mitigation and use linear parser
  scans when callers intentionally raise the limit.
- Ignore prototype-sensitive parser-controlled keys.
- Correct quoted parameter parsing for semicolons, commas, and escaped quotes.
