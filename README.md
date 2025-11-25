# StacksTokenize

A Stacks (Clarity) smart contract project for tokenizing real-world assets as semi-fungible tokens (SFTs). This repository contains the Clarinet-based contract `contracts/StacksTokenize.clar`, unit tests under `tests/`, and the project configuration for local development and testing.

## Table of contents

- Project summary
- Features
- Requirements
- Quick start
- Development & testing
- Contract overview
  - Key maps & constants
  - Public/read-only functions
- Example usage (testing harness)
- Notes on security & design
- Contributing
- License

## Project summary

`StacksTokenize` is a Clarinet/Clarity contract implementing an advanced real-world asset tokenization pattern. It creates asset-backed SFTs, supports KYC mappings, price feeds, dividend claims, and on-chain governance proposals/voting for asset-specific decisions.

This repository includes:
- `contracts/StacksTokenize.clar` — main contract source
- `tests/StacksTokenize.test.ts` — example tests using the Clarinet test harness (simnet)
- `Clarinet.toml`, `package.json`, `tsconfig.json`, and vitest config for local development and tests

## Features

- Register real-world assets with metadata URI and an initial asset value
- Maintain SFT token balances per asset
- KYC status tracking per address
- Price feed map per asset (oracle + timestamp)
- Dividend accounting and claims
- Proposal creation and voting with minimum vote thresholds
- Input validation and error codes for robust behavior

## Requirements

- Node.js (recommended v16+)
- npm
- Clarinet (for running `clarinet check` and local simulation)

If you don't already have Clarinet installed, follow the official setup instructions: https://github.com/hirosystems/clarinet

## Quick start

1. Install npm dependencies:

```bash
npm install
```

2. Run contract checks (clarity analysis & unit tests using Clarinet):

```bash
# run clarity checks (requires Clarinet installed)
clarinet check

# run JavaScript tests (vitest) defined in package.json
npm test
```

Note: This project includes a `check contracts` task in the workspace tasks which executes `clarinet check`.

## Development & testing

- Tests are located in `tests/`. They use the Clarinet `simnet` test harness (see `tests/StacksTokenize.test.ts` for an example).
- Use `simnet.getAccounts()` to get the test accounts provided by Clarinet.
- Use `simnet.callReadOnlyFn(contract, functionName, args, sender)` to call read-only functions in tests.

Example read-only call pattern used in tests:

```ts
// Generic pattern shown in the example test
const accounts = simnet.getAccounts();
const wallet = accounts.get("wallet_1")!;
const { result } = simnet.callReadOnlyFn("<contract-name>", "<read-only-fn>", [/* args */], wallet);
// assert on result
```

Refer to Clarinet docs for advanced usage of the test harness: https://docs.hiro.so/stacks/clarinet-js-sdk

## Contract overview

File: `contracts/StacksTokenize.clar`

High-level structures used by the contract:

- Maps
  - `assets` — asset metadata and state keyed by `asset-id`
  - `token-balances` — token balances per `(owner, asset-id)`
  - `kyc-status` — KYC approval, level, expiry per address
  - `proposals` — governance proposals keyed by `proposal-id`
  - `votes` — per-proposal votes mapping `(proposal-id, voter)` to vote amount
  - `dividend-claims` — tracks last claimed dividend amount per `(asset-id, claimer)`
  - `price-feeds` — stores price, decimals, last-updated height, oracle principal for each asset

- Important constants
  - `contract-owner` — owner who can register assets
  - `tokens-per-asset` — number of SFT units minted per asset (e.g. 100,000)
  - Configured min/max values for asset value, durations, KYC levels, expiry, etc.

### Public / read-only functions

Key functions exposed by the contract (summary):

- register-asset(metadata-uri, asset-value)
  - Owner-only. Registers a new asset with URI and asset-value. Mints the SFT supply to the owner and returns the new `asset-id`.

- get-asset-info(asset-id) -> (asset record | none)
  - Read-only. Returns stored asset metadata and state.

- get-balance(owner, asset-id) -> uint
  - Read-only. Returns token balance for `owner` and `asset-id`.

- get-proposal(proposal-id) -> (proposal record | none)
  - Read-only. Returns a proposal's stored record.

- get-vote(proposal-id, voter) -> (vote record | none)
  - Read-only. Returns a voter's vote on a proposal, if any.

- get-price-feed(asset-id) -> (price-feed record | none)
  - Read-only. Returns the price feed stored for the asset.

- get-last-claim(asset-id, claimer) -> uint
  - Read-only. Returns the last claimed dividend checkpoint for claimer.

- claim-dividends(asset-id)
  - Public. Claims any pending dividends for the calling `tx-sender` (requires positive claimable amount).

- create-proposal(asset-id, title, duration, minimum-votes)
  - Public. Creates a governance proposal for an asset. Requires the sender to hold a minimum token threshold.

- vote(proposal-id, vote-for(bool), amount)
  - Public. Casts a vote using a specified amount of tokens for/against a proposal. Enforces no double-voting and voting window.

### Error handling

The contract defines a set of error codes for common failure modes (owner-only, not-found, invalid inputs, KYC required, vote-related errors, price expiry, etc.). Tests should assert on these error values when relevant.

## Example: writing a test case (outline)

1. Use the Clarinet simnet harness in your test file:

```ts
import { describe, it, expect } from "vitest";

const accounts = simnet.getAccounts();
const wallet = accounts.get("wallet_1")!;

describe("StacksTokenize tests", () => {
  it("reads an asset balance", () => {
    const { result } = simnet.callReadOnlyFn("StacksTokenize", "get-balance", [], wallet);
    // make assertions on result
  });
});
```

2. For state-changing calls, use the Clarinet transaction helpers from the test harness (see Clarinet docs for the exact transaction helper names and patterns).

## Notes on security & design

- Ownership: only `contract-owner` may register new assets; ensure keys are secured in production.
- KYC & price feeds: the contract keeps KYC levels and price feed oracles on-chain — these must be managed by trusted off-chain oracles/actors.
- Limits: the contract enforces min/max asset values and durations to prevent extreme inputs.
- Auditing: contracts dealing with asset tokenization and dividends should be audited before mainnet deployment.

## Contributing

- Fork the repo, create a branch, and open a PR with a clear description and tests for any behavior changes.
- Keep code style consistent with existing Clarinet/Clarity patterns and include unit tests in `tests/`.

## License

Specify your license here (e.g., MIT). If you have a LICENSE file, reference it.

---
