## 0.15.0 (2026-12-21)

### 🚀 Features

- The schema types are generated with GraphQL Code Generator 8, which no longer emits its helper types. `Exact`, `MakeOptional`, `MakeMaybe`, `MakeEmpty` and `Incremental` are no longer exported; if you used one, declare it in your own code. The schema types now also describe the migration of a disclosure, issuance or verification to its credential's live version: `DisclosureCredentialMigration`, `IssuanceCredentialMigration`, `MappingIssuanceMigration` and `MappingVerificationMigration` with their attribute and link types, and the arguments of the four `migrate…` mutations.

### 🩹 Fixes

- The guides link to the right places: Ver.iD Studio at https://studio.ver.id/, the GraphQL API at https://graphql.ver.id, and this repository's issue tracker.
- Built with tsup 9 and esbuild 0.28. The public API is unchanged.

### 🧱 Updated Dependencies

- Updated @ver-id/core to 0.3.1

### ❤️ Thank You

- kuldeep
- Sten Reijers

## 0.14.0 (2026-11-11)

### 🚀 Features

- The exported schema types now follow the platform's current schema: `requireExplicitConsent` and the `NL_WALLET_DEMO` enum value are removed, and the embedded appearance types are added. The SDK is now released from Ver.iD's internal repository; GitHub is a read-only mirror.

### 🧱 Updated Dependencies

- Updated @ver-id/core to 0.3.0

### ❤️ Thank You

- kuldeep

## 0.13.0 (2026-10-30)

### 🩹 Fixes

- **@ver-id/graphql-client:** read credential name and locales from the live version ([534360c](https://github.com/ver-id/verid-sdk-js-mono/commit/534360c))

### 🧱 Updated Dependencies

- Updated @ver-id/core to 0.2.0

### ❤️ Thank You

- kuldeep

## 0.12.0 (2026-08-13)

### 🚀 Features

- ⚠️  publish @ver-id/core as a standalone package ([b9b6a1c](https://github.com/ver-id/verid-sdk-js-mono/commit/b9b6a1c))

### ⚠️  Breaking Changes

- publish @ver-id/core as a standalone package  ([b9b6a1c](https://github.com/ver-id/verid-sdk-js-mono/commit/b9b6a1c))
  The published packages are no longer self-contained bundles.
  @ver-id/core is now a separate runtime dependency, declared by each client and
  installed automatically like any other transitive dependency.
  No source changes are required. Every export is still available under the same
  name from the same package, and constructor options are unchanged. This is
  marked breaking because the published artifact's dependency footprint changed,
  which matters if you vendor dependencies, install from an offline mirror, or
  maintain an allowlist of permitted packages: @ver-id/core now has to be
  permitted alongside the client you install.

### ❤️ Thank You

- Maurits van Riezen

## 0.11.3 (2026-08-13)

### 🚀 Features

- ⚠️  publish @ver-id/core as a standalone package ([b9b6a1c](https://github.com/ver-id/verid-sdk-js-mono/commit/b9b6a1c))

### ⚠️  Breaking Changes

- publish @ver-id/core as a standalone package  ([b9b6a1c](https://github.com/ver-id/verid-sdk-js-mono/commit/b9b6a1c))
  The published packages are no longer self-contained bundles.
  @ver-id/core is now a separate runtime dependency, declared by each client and
  installed automatically like any other transitive dependency.
  No source changes are required. Every export is still available under the same
  name from the same package, and constructor options are unchanged. This is
  marked breaking because the published artifact's dependency footprint changed,
  which matters if you vendor dependencies, install from an offline mirror, or
  maintain an allowlist of permitted packages: @ver-id/core now has to be
  permitted alongside the client you install.

### 🧱 Updated Dependencies

- Updated @ver-id/core to 0.1.0

### ❤️ Thank You

- Maurits van Riezen

## 0.11.2 (2026-08-07)

Version bump only.

## 0.11.1 (2026-05-27)

Version bump only.

## 0.11.0 (2026-04-13)

### ⚠️  Breaking Changes

Renamed Provider to Handler and Scheme to Trust per RFC 0010:

- `ProviderEntity` and `SchemeEntity` were removed
- `getProvider` / `getProviders` and `getScheme` / `getSchemes` were removed
- JWT field renames, including `schemeUuid` → `trustUuid` and
  `providerUuid` → `handlerUuid`
- `LocaleEntity.i18n` was removed

### 🚀 Features

- remove Handler from GraphQL layer, add join table entities

## 0.10.0 (2026-03-22)

Version bump only.

## 0.9.0 (2026-03-11)

### 🩹 Fixes

- bump packages and fix typecheck (`@apollo/client` 4.0.7 → 4.1.6, graphql-codegen, `graphql`)
- updates to lint, test, typecheck, build and yarnrc

## 0.8.2 (2026-02-20)

### 🩹 Fixes

- update readme

## 0.8.1 (2026-02-20)

### 🩹 Fixes

- formatting

## 0.8.0 (2026-02-20)

### 🚀 Features

- update readme

## 0.7.1 (2026-02-20)

Version bump only.

## 0.7.0 (2026-02-20)

### 🚀 Features

- publish npm package

## 0.6.4 (2026-01-19)

### 🩹 Fixes

- bundle everything in the final package

## 0.6.3 (2026-01-18)

Version bump only.

## 0.6.2 (2026-01-12)

### 🩹 Fixes

- intent endpoint

## 0.6.1 (2025-11-07)

### 🩹 Fixes

- include content type for intent

## 0.6.0 (2025-11-06)

### 🚀 Features

- code refactoring

## 0.5.0 (2025-11-05)

Version bump only.

## 0.4.0 (2025-10-28)

### 🚀 Features

- add new node sample app

## 0.3.1 (2025-10-23)

Version bump only.

## 0.3.0 (2025-10-23)

### 🚀 Features

- add sample vue app

## 0.2.2 (2025-10-23)

### 🩹 Fixes

- update readme

## 0.2.1 (2025-10-23)

Version bump only.

## 0.2.0 (2025-10-23)

### 🚀 Features

- bundle core types

## 0.1.5 (2025-10-22)

Version bump only.

## 0.1.4 (2025-10-22)

Version bump only.

## 0.1.3 (2025-10-22)

Version bump only.

## 0.1.2 (2025-10-22)

### 🩹 Fixes

- use explicit types
- use correct types

## 0.1.1 (2025-10-22)

### 🩹 Fixes

- update deps
- add missing deps

## 0.1.0 (2025-10-22)

### 🚀 Features

- add libs and packages
