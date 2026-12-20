# Troubleshooting & Q&A

## Q&A

### Why is DNS over HTTPS (DoH) enabled by default and locked in normal settings?

XrayFA enables **DNS over HTTPS (DoH)** by default (`https://dns.google/dns-query`, `https://cloudflare-dns.com/dns-query`) and hides the switch from standard settings for three practical reasons:

- **Protection against DNS poisoning and hijacking:** Classic UDP port 53 queries are sent in plaintext and can be easily intercepted, spoofed, or tampered with by ISPs, public Wi-Fi, or network middleboxes. DoH encrypts DNS queries over HTTPS.
- **Compatibility with TCP-only proxies and restrictive networks:** Many proxy protocols, nodes, or local networks do not forward UDP traffic reliably (or block port 53 outright). Because DoH runs over TCP/HTTPS, DNS resolution continues to work even when UDP is unavailable.
- **Safer defaults for everyday use:** Disabling DoH falls back to plaintext UDP DNS, which is a frequent cause of DNS leaks or "connected, but sites won't load" issues. In standard settings, you can still customize the **DNS over HTTPS (DoH) servers** list without disabling DoH itself.

#### How to disable DoH (Developer mode)

If your network or testing setup specifically requires a classic UDP DNS resolver, you can turn off DoH in **Developer options**:

1. Open **Settings → About** and tap **Version** **7 times** consecutively to enable Developer mode.
2. Scroll down to the newly unlocked **Developer options** section.
3. Turn off **Use DNS over HTTPS (DoH)**.
4. Optionally configure **UDP DNS servers** using comma-separated IPv4 or IPv6 addresses (hostnames are not accepted to prevent bootstrap loops).

> [!NOTE]
> Tapping **Exit developer mode** automatically re-enables **Use DNS over HTTPS (DoH)** and restarts the active VPN session if it was using UDP DNS.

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
