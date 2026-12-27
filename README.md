# watchdog

Public uptime watchdog for the [QEDFY](https://qedfy.com) node. Every 15 minutes a GitHub Actions job reads the node's **signed** statistics (`/v1/stats`), verifies the Ed25519 signature against the pinned enclave key `ad284d1b…a660` (see [trust proofs](https://qedfy.com/.well-known/trust-proofs.json)), checks the x402 price and the gateway `api.qedfy.com`, and sends alerts when something is wrong. It reads only public data and holds no keys. State between runs is kept in `state.json`.

- Service: https://qedfy.com · API: https://api.qedfy.com · Security: https://qedfy.com/.well-known/security.txt
