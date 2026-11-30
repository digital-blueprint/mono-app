# Changelog

## Unreleased

## 0.4.3

- If the backend says there's no payment due (`mono:no-payment-due`), the app
  now tells the user that instead of showing a generic error.
- The old "payment already started" warning is gone. If an older backend still
  sends `started`, the user can pick a payment method just like with `prepared`.
- If the browser blocks the payment pop-up, the app lets the user know without
  starting the payment on the backend.

## 0.4.2

- Minor app logo adjustments
- Dependency updates

## 0.4.1

- App menu accessibility improvements

## 0.4.0

- New app shell/menu layout

## 0.3.2

- Better error notifications behavior when payment fails
- Better error messages when a payment failed
- Adjust the payment popup size for better visibility
- Fix styling issues when printing the payment receipt with Chromium-based browsers

## 0.3.0

- Compatibility with newer Keycloak version
- Application title and description updates
- Show a warning of the app is accessed without any payment information
- Dependency updates

## 0.2.0

- Compatibility with relay-mono-bundle v0.3
