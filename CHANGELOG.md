# Changelog

All notable changes to this package are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and versioning follows [SemVer](https://semver.org/).

## [0.6.0] - 2026-12-17

### Added

- `Plan.Currency` and `PurchaseResult.Currency` (`"brl"` or `"usd"`): the currency of
  the amounts. Packages and purchases are charged in the account currency, and English
  (en-US) accounts buy in USD. Empty on servers that predate the field.

### Documentation

- Balance, auto-recharge threshold and alert threshold are in **credits** (1 credit =
  1 SMS segment), not BRL; `Balance.Currency` is always `"credits"`.
  `SMSTypeItem.Price`/`Sale` are a legacy BRL reference. Minimum one-off purchase:
  500 credits.
- README with the current offer (10 free SMS).

### Compatibility

- No breaking change: only new struct fields. The version jumps from 0.4.0 to 0.6.0 to
  stay aligned across the four SDKs.

## [0.4.0] - 2026-07-02

### Added

- Optional freshness check (anti-replay) for webhooks:
  `VerifyWebhookSignatureWithFreshness(body, signatureHeader, secret, toleranceSeconds)`
  rejects deliveries outside the window. Deduplicate by `id` for idempotency.

### Compatibility

- Additive and backward compatible.

## [0.3.0] - 2026-07-01

### Added

- First release of the official **Go** SDK for SMSGo, at parity with the public
  `v1` API and the Node SDK (`@orynlabs/smsgo`).
- Transparent two-step auth (SMSGo-key → 48h Bearer token) with an in-memory,
  mutex-guarded token cache; the token is refreshed early (47h) and refreshed
  once + retried once on HTTP 401.
- `Client` with:
  - SMS: `Send`, `SendBulk`, `List`, `Get`, `GetNumbers`, `GetSMSTypes`.
  - Account: `GetBalance`, `GetAutoRecharge`, `SetAutoRecharge`, `GetWebhook`, `SetWebhook`.
  - Mode: `Mode`, `ResolveMode` — `live`/`test` from a `test_` key.
  - Namespaces `Client.Billing` (`Plans`, `Cards`, `Invoices`, `Purchase`),
    `Client.Contacts` and `Client.Lists` (`List`/`Create`/`Get`/`Update`/`Delete`).
- Single error type `smsgo.Error` (`Status`, `Code`, `Message`, `Details`,
  `FieldErrors`) with a stable code map, plus the `AsError` helper.
- `VerifyWebhookSignature` — constant-time HMAC-SHA256 verification of the
  `X-SMSGo-Signature` header over the raw body.
- Zero runtime dependencies (standard library only). Requires Go 1.21+.

### Divergence from the Node SDK

- Every network method takes a `context.Context` as its first argument — the
  idiomatic Go way to carry deadlines and cancellation.
