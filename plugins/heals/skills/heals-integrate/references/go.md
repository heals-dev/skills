# Go SDK

Source of truth: heals-dev/sdk-go `README.md` (sdk-go). It covers link setup,
remedies, signals, vitals, the reconnect and rollback rules, and every option.

- Start the link where the service starts; stop it on shutdown.
- Register remedies with honest reversibility and blast radius, each with
  its undo when it has one.
- Vendor it from source with a Go `replace` directive until it is published.
- Worked example: heals-dev/cookbooks `polyglot-shop/checkout`.
