# Troubleshooting & FAQ

## Frequently Asked Questions

### Connected, but unable to access websites

1. Disconnect and confirm the device has working internet access without the VPN.
2. Verify that the node has not expired or been disabled and that credentials are accurate.
3. Test against a second node known to work.
4. Check whether **per-app proxy** includes or excludes the affected app.
5. Review **routing** and **DNS** settings.
6. Inspect the in-app logs for connection or TLS errors.

### Unable to import a node or subscription

- Make sure the copied link is complete and contains no extra surrounding text.
- Use **Subscriptions** for subscription URLs, **Config** import for individual node links, and the **JSON** import flow for complete Xray configurations.

### Connection drops when the screen is off or in the background

OEM battery optimization and background process limits are the most common cause on Android. Allow unrestricted background activity, enable auto-start (where applicable), and keep notification permissions enabled on Android 13+.

For step-by-step `adb logcat` capture commands and OEM-specific battery settings (ColorOS, MIUI/HyperOS, OriginOS, EMUI/HarmonyOS, Stock Android), see [docs/TROUBLESHOOTING.md](https://github.com/Q7DF1/XrayFA/blob/main/docs/TROUBLESHOOTING.md).

### Complete JSON configurations show no traffic speed or latency

Because complete JSON configurations can define custom outbounds and routing pipelines, some latency tests and rate statistics do not apply in the same way as standard nodes. Verify connectivity directly and check logs instead.

### Is iOS available?

Not yet. Although the repository uses Kotlin Multiplatform and contains iOS scaffolding, no official iOS build has been released.

---

## Reporting Issues

Search [existing issues](https://github.com/Q7DF1/XrayFA/issues) before opening a new one. Include the following details so maintainers can reproduce the problem:

```text
App version:
Installation channel: GitHub Releases / F-Droid / self-built
Device model:
Android version:
Problem description:
Steps to reproduce:
Expected result:
Actual result:
Relevant logs or screenshots:
```

For connectivity issues, also mention the **protocol**, **transport**, and whether the issue affects only a specific node, network, or application.

> [!CAUTION]
> **Redact sensitive data before posting.** Remove subscription URLs, passwords, UUIDs, short IDs, private keys, server addresses, and access tokens from all logs and screenshots.
