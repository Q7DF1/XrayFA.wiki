# Routing, DNS & JSON Configs

## Routing & Per-App Proxy

**Routing** decides how traffic entering the VPN is dispatched, while **per-app proxy** decides which Android apps send traffic to the VPN in the first place.

| Mode | Behavior |
| --- | --- |
| **Global** | Applies a global proxy policy to traffic handled by the VPN |
| **Routing** | Matches traffic against routing rules (domain, IP, or region) to proxy, direct, or block |

> [!NOTE]
> Global mode is still governed by per-app proxy settings and configuration type; it does not necessarily force every app on the device through the proxy.

### Per-App Proxy (Android)

Before selecting applications, confirm whether your active mode is set to **proxy selected apps** or **bypass selected apps** — the two modes have opposite effects.

If only specific apps fail to connect, inspect per-app proxy settings first, then routing rules.

---

## DNS Settings

XrayFA uses **DNS over HTTPS (DoH)** by default (`https://dns.google/dns-query`, `https://cloudflare-dns.com/dns-query`) to keep DNS encrypted and reliable across TCP-only proxies and restrictive networks.

- You can customize HTTPS endpoints under **DNS over HTTPS (DoH) servers** in Settings.
- Keep the defaults initially and verify your node works before changing resolvers.
- Confirm that any custom resolver is reachable on your current network, and change one setting at a time.
- If you specifically need classic **UDP DNS**, you can disable DoH via **Developer options** — see [Troubleshooting & Q&A](Troubleshooting-and-FAQ#why-is-dns-over-https-doh-enabled-by-default-and-locked-in-normal-settings).
- Complete Xray JSON configurations keep their own `dns` section and may behave differently from standard nodes.

---

## Complete Xray JSON Configurations

Import a complete Xray JSON configuration when you want full control over outbounds, routing rules, and DNS.

### Import Requirements

- **Encoding & size:** UTF-8 encoded, maximum **1 MiB**.
- **Validity:** Must be a complete Xray configuration supported by the app.
- **File paths:** External file references require separate handling; desktop paths cannot be assumed to exist on Android.

XrayFA preserves your file's `outbounds`, `routing`, and `dns` sections, adapts the selected inbound for the Android VPN, and adds a dedicated DNS channel.

> [!IMPORTANT]
> If your routing rules match `inboundTag`, select the corresponding inbound tag during import as prompted so existing rule matches continue to work.

### Limitations

Compared to standard nodes, complete JSON configurations have limitations for:

- Node-link sharing
- Offline latency tests
- App-managed pre/post proxy chains
- Traffic-rate statistics

> [!WARNING]
> Always keep a separate backup of your original JSON file. Do not rely on standard node sharing to back up a complete JSON configuration.
