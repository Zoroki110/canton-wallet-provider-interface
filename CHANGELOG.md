# Changelog

All notable changes to `@canton-wallet/provider-interface` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this package follows [semver](https://semver.org/).

## 0.1.0 — 2026-04-19 — Initial draft

First publishable draft of the Canton wallet provider interface. Types-only package, zero runtime dependencies.

### Added

Core data types (`src/types.ts`):

- `Holding` — a fungible-instrument holding owned by the connected party.
- `DisclosedContract` — a disclosed contract supplied alongside a prepared or submitted command.
- `Command` — opaque ledger-API command, forwarded verbatim by the wallet.
- `PrepareTransferPayload` — input to `prepareTransfer`.
- `PreparedTransfer` — canonical output of `prepareTransfer`.
- `SubmitMode` — `'WAIT' | 'ASYNC'`.
- `SubmitOptions` — options for `submitTransaction` and `submitAndWaitForTransaction`.
- `SubmitResult` — result of a successful `submitAndWaitForTransaction`.
- `TransactionStatus` — `'PENDING' | 'COMMITTED' | 'FAILED'`.
- `TransactionUpdate` — asynchronous update emitted via `onTransactionUpdate`.
- `Contract` — an active contract returned by `getActiveContracts`.
- `AccountInfo` — basic account info for display and sanity checks. `network` is typed as `SupportedNetwork` (not loose `string`) so the canonical-shape rule holds end-to-end.
- `WalletErrorCode` — string-literal union of typed error codes.
- `WalletError` — canonical error contract.
- `SupportedNetwork` — `'mainnet' | 'devnet' | 'testnet'`. Lives in `types.ts` so both `InitConfig.network` and `AccountInfo.network` can reference the same literal union.

Provider interface (`src/provider.ts`):

- `InitConfig` — argument to `init`.
- `ConnectResult` — return value of `connect`.
- `CantonWalletProvider` — the main interface every wallet implements.

Discovery events (`src/discovery.ts`):

- `CantonWalletInfo` — wallet metadata surfaced in dApp UI.
- `CantonWalletAnnounceDetail` — payload of `canton:announceProvider`.
- `CantonWalletAnnounceEvent` — event type for `canton:announceProvider`.
- `CantonWalletRequestEvent` — event type for `canton:requestProvider`.

### Notes

- All field names are strict camelCase. No snake_case fallback and no multi-shape fallback is tolerated by the interface.
- `Command`, `SubmitResult.events`, `TransactionUpdate.updateData`, and `Contract.payload` are intentionally opaque (`Record<string, unknown>` or `unknown`). Pinning their shape in this package would couple every wallet implementation to a specific Canton ledger-API version.
- `prepareTransfer` is a top-level method of the interface, never nested under a sub-object.
- Implementations MUST NOT apply hidden client-side rate limiting. Rate-limit signals MUST be surfaced as `WalletError { code: 'RATE_LIMITED' }`.
