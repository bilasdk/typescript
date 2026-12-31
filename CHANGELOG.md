# Changelog

## 1.0.1

A new page for npm and GitHub, with samples for payments, errors, webhooks and payouts. The code is the same as in 1.0.0.

## 1.0.0 (2026-06-03)

First stable release of the official Bila TypeScript SDK, published as [`@usebila/sdk`](https://www.npmjs.com/package/@usebila/sdk).

### Features

- **Accounts** — retrieve accounts, list accounts, and check balances
- **Banks** — list supported banks and financial institutions
- **Collections** — collect payments via mobile money, including status lookup by reference
- **Transfers** — send payouts via bank transfer and mobile money, including status lookup by reference
- **Transfer recipients** — create and manage bank account and mobile money payout recipients
- **Transactions** — retrieve and list transaction history
- **Resolve** — verify bank account and mobile money account details
- **Webhooks** — create, update, list, and deactivate webhooks; view deliveries and events; rotate secrets
- **Client** — typed request/response models, production and sandbox environments, and structured API errors

### Documentation

- README with installation, usage, error handling, and runnable examples
- API reference in [api.md](api.md)
