[Home](Home) · [简体中文](简体中文) · [English](English)

# XrayFA User Guide

XrayFA is an open-source proxy client based on [Xray-core](https://github.com/XTLS/Xray-core), built with Kotlin Multiplatform. It provides node management, subscription updates, routing, and DNS configuration.

**Android downloads are available for Android 9.0 and later. iOS has not been officially released.**

You need to supply a working node link, subscription URL, or complete Xray JSON configuration.

## Download and installation

- [GitHub Releases](https://github.com/Q7DF1/XrayFA/releases)
- [F-Droid](https://f-droid.org/packages/com.android.xrayfa/)

Read the release notes for your version. If multiple APK architectures are available, use this table:

| Architecture | Devices |
| --- | --- |
| arm64-v8a | Most recent Android phones and tablets |
| armeabi-v7a | Some older 32-bit ARM devices |
| x86_64 / x86 | Matching emulators or devices |
| Universal APK | Use when unsure, if offered in the release |

Packages from different channels may use different signing keys. Switching channels may require uninstalling. **Uninstalling clears local app data; save important configurations first.**

## Quick start

1. Install the app and import node links, or add and update a subscription.
2. Select a node from the configuration list.
3. Start the connection on Home and allow Android's VPN permission request.
4. Check the connection status and try accessing a service through the proxy.

## Node management

### Import and edit

Use the clipboard, QR code import, or node editor. A node link usually describes one node; a subscription URL retrieves and updates a group of nodes. Use the appropriate entry point for each.

When editing manually, match the server's protocol, address, port, UUID or password, transport, and TLS parameters. Required fields depend on the protocol; follow your node provider's instructions.

### Latency tests

A latency test helps assess reachability. It does not measure download speed or guarantee access to every website or app. Server load, network conditions, and routing also affect performance.

Complete Xray JSON configurations have limitations for latency tests.

### Sharing

Ordinary nodes can be shared as links or QR codes. These may contain authentication details; share only with people you trust.

Link sharing is limited for complete JSON configurations. Sharing an ordinary node is not a backup of a complete configuration.

## Subscription management

1. Open subscription management and add a subscription.
2. Enter its name and URL, save, and update it.
3. Select a node after the update succeeds.

Update the subscription when your provider changes its nodes. If an update fails, check your network, URL validity, and any access requirements imposed by the provider.

Distinguish download, parsing, and storage errors. A URL that opens in a browser may return a login or error page rather than a supported subscription.

**Subscription URLs may contain access tokens. Treat them like passwords.**

## Routing and per-app proxy

Routing determines how traffic is handled. Per-app settings determine which applications send traffic through the VPN.

| Mode | Purpose |
| --- | --- |
| Global | Applies a global proxy policy to traffic handled by the VPN |
| Routing | Determines traffic destinations using routing rules |

Global mode is still subject to per-app settings and configuration type; it does not necessarily proxy all traffic on the device.

Use routing settings and custom rules to adjust destinations by domain, IP, or region.

Android supports per-app proxy settings. Check whether your selected mode proxies selected apps or bypasses selected apps before choosing them; these have opposite effects.

If only certain apps fail, check per-app settings, then routing rules.

## DNS settings

DNS resolves domain names to IP addresses. Incorrect settings can leave some websites inaccessible even when connected.

The app provides DNS over HTTPS (DoH) and UDP DNS options. Keep the defaults initially and confirm that the node works before making changes.

- Make sure the resolver is reachable on your current network.
- Change one setting at a time to assess its effect.
- Restore the previous settings if a change causes problems.

Complete Xray JSON configurations retain their own DNS settings and may behave differently from ordinary nodes.

## Complete Xray JSON configurations

Use a complete Xray JSON configuration when you need to manage outbounds, routing, and DNS yourself.

### Import requirements

- UTF-8 encoding, with a file size no greater than **1 MiB**.
- A complete Xray configuration accepted by the app.
- External file references need separate handling; desktop file paths cannot be assumed to work on a phone.

The app preserves the file's outbounds, routing, and DNS, adapts the selected inbound for the mobile VPN, and adds a dedicated DNS channel.

If routing rules match `inboundTag`, select the corresponding inbound tag as instructed to preserve those matches.

### Limitations

Link sharing, offline latency tests, app-managed pre/post proxy chains, and traffic-rate statistics have limitations with complete JSON configurations.

**Keep a separate copy of the original JSON file. Do not rely on ordinary node sharing to back up a complete configuration.**

## Supported protocols and transports

| Type | Supported |
| --- | --- |
| Proxy protocols | VLESS, VMess, Shadowsocks, Trojan, Hysteria2, SOCKS, HTTP |
| Transports | RAW (TCP), XHTTP, WebSocket (WS), gRPC, HTTPUpgrade, KCP, XDRIVE (VLESS) |

Support for specific parameters and combinations depends on the installed version's parser, editor, and Xray-core.

## Frequently asked questions

### Connected, but unable to access websites

1. Disconnect and check that the device can access the network normally.
2. Check whether the node has expired or been disabled and whether credentials are correct.
3. Compare with a known working node.
4. Check whether per-app settings include the affected app.
5. Check routing and DNS.
6. Look for errors in the app logs.

### Unable to import a node

Check that the link is complete and contains no surrounding explanatory text. Use subscription management for subscription URLs and the JSON entry point for complete JSON configurations.

### Connection drops when the screen is off

Check system restrictions on background activity, battery use, and autostart. Settings vary by manufacturer. See the [troubleshooting document](https://github.com/Q7DF1/XrayFA/blob/main/docs/TROUBLESHOOTING.md) for more information.

### JSON configurations show no traffic rate or latency

Complete configurations can define their own outbounds and rules. Some statistics and tests cannot use the same handling as ordinary nodes. Check actual connectivity and logs instead.

### Is iOS available?

iOS has not been officially released. The presence of iOS code in the repository does not mean an official installation package is available.

## Reporting issues

Check [existing issues](https://github.com/Q7DF1/XrayFA/issues) first. Include the following when reporting a new problem:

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

For connectivity problems, include the protocol and transport and whether the issue affects only a particular node, network, or app.

Remove subscription URLs, passwords, UUIDs, access tokens, and other sensitive information before submitting.

## Project and developer documentation

- [Repository](https://github.com/Q7DF1/XrayFA)
- [README and build instructions](https://github.com/Q7DF1/XrayFA/blob/main/README.md)
- [Releases](https://github.com/Q7DF1/XrayFA/releases)
- [Contribution guide](https://github.com/Q7DF1/XrayFA/blob/main/CONTRIBUTING.md)
- [CodeWiki](https://codewiki.google/github.com/q7df1/xrayfa)

Build requirements can change between versions. Follow the configuration in the corresponding source revision.

