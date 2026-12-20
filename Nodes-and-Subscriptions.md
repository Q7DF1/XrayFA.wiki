# Nodes & Subscriptions

## Managing Nodes

### Importing & Editing

XrayFA supports importing nodes via **clipboard**, **QR code**, **complete Xray JSON**, or manual entry in the node editor.

- A **node link** typically defines a single proxy node.
- A **subscription URL** fetches and updates a group of nodes — use the subscription entry point rather than the single-node import flow.

When editing a node manually, make sure the protocol, server address, port, UUID or password, transport, and TLS/REALITY fields match your server configuration.

### Latency Tests

Latency tests check basic reachability and round-trip time to a node.

- They do **not** measure download throughput or guarantee access to every website or app.
- Real-world performance also depends on server load, routing rules, and local network conditions.

> [!NOTE]
> Complete Xray JSON configurations have limitations with latency tests. See [Routing, DNS & JSON Configs](Routing-DNS-and-JSON#limitations).

### Sharing Nodes

Standard nodes can be exported as share links or QR codes.

> [!WARNING]
> Share links and QR codes contain authentication credentials (such as UUIDs or passwords). Only share them with people you trust. Standard node sharing is **not** a backup for complete Xray JSON configurations.

---

## Managing Subscriptions

1. Open the **Subscriptions** screen and add a new subscription.
2. Enter a display name and the subscription URL, then save and update.
3. Once the update finishes, return to the node list and select a node.

Re-run the subscription update whenever your provider updates its servers. If an update fails, verify network connectivity, check that the URL is complete and active, and check whether the provider imposes specific access requirements.

> [!TIP]
> A subscription URL that loads in a web browser may return an HTML login or error page rather than a valid subscription payload. Check the error message to distinguish download, parsing, and storage failures.

> [!WARNING]
> Subscription URLs often embed personal access tokens. Treat them like passwords and never paste them into public issues or logs.
