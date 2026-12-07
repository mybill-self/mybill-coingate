# CoinGate integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `coingate`
- Class: `Modules\PaymentGateways\Coingate\CoingateGateway`
- Installed path: `modules/payment-gateways/coingate/CoingateGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_token` (password), required — API Token. From Account Settings > API in your CoinGate dashboard. Sandbox tokens come from sandbox.coingate.com.
- `receive_currency` (select) — Settle in. What CoinGate converts the payment into before paying you out.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
