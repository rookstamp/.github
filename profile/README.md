![Rookstamp — Software licensing, simplified. A violet glass rook floats above a dark chessboard.](./banner.png)

## License keys for desktop apps

We're building Rookstamp for independent developers who want to issue license keys, set installation limits and manage access from one dashboard.

**In development.** The dashboard works locally. Public access and the Python SDK are still on the roadmap.

### What works today

- **Register an app** and get a public application ID for future integrations.
- **Issue a license** with an expiration date or lifetime access. Copy the full key once, then identify it by its last four characters.
- **Manage access** by extending a license, suspending it temporarily or revoking it permanently.

### What we're building next

The first integration will let a desktop app activate a license, check it online and release a slot when someone moves to a new computer.

| Component | Status |
| --- | --- |
| Application and license dashboard | Working in local builds |
| HTTP API for activation, validation and deactivation | In development |
| Python SDK and example desktop app | Planned |

### Building a desktop app?

We're looking for feedback on license transfers. When a customer replaces a computer and can no longer access the old one, how do you free up their license today?

[Share your workflow](mailto:contact@rookstamp.dev) · [Get support](mailto:support@rookstamp.dev) · [Report a security issue privately](mailto:security@rookstamp.dev)

Please keep license keys, tokens and customer data out of messages and public issues.
