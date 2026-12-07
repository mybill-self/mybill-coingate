# CoinGate for MyBill

Crypto payments (BTC, ETH, USDT and more) through CoinGate. Every callback is re-checked against the CoinGate API before an invoice is marked paid.

This is the official CoinGate payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- CoinGate website: https://coingate.com
- CoinGate API documentation: https://developer.coingate.com/docs

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, CHF, SEK, NOK, DKK, PLN, CZK, RON, INR, SGD, ZAR, BRL and MXN

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **CoinGate** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the CoinGate credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Token | password | Yes |
| Settle in | select | No |

- **API Token** — From Account Settings > API in your CoinGate dashboard. Sandbox tokens come from sandbox.coingate.com.
- **Settle in** — What CoinGate converts the payment into before paying you out.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-coingate/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
