# Changelog

## Unreleased
- The package registers through the module manager only, not Laravel package discovery.
- Tests run standalone and in CI.
- Fixed: the 3-D Secure redirect URL is read from the intent array, which PHPStan can check.

## 1.0.0
- Initial unified Stripe adapter extending `liberusoftware/payment-contracts` with latest `StripeClient` API version pinning and per-request idempotency keys.
