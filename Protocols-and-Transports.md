# Protocols & Transports

XrayFA builds on [Xray-core](https://github.com/XTLS/Xray-core) and supports the following proxy protocols and transport layers:

## Proxy Protocols

| Protocol | Notes |
| --- | --- |
| **VLESS** | Supports standard transports as well as XDRIVE |
| **VMess** | Standard VMess link and editor support |
| **Shadowsocks** | Standard Shadowsocks link and editor support |
| **Trojan** | Standard Trojan link and editor support |
| **Hysteria2** | Supported via Xray-core |
| **SOCKS** | Standard SOCKS proxy outbound |
| **HTTP** | Standard HTTP proxy outbound |

## Network Transports

| Transport | Notes |
| --- | --- |
| **RAW (TCP)** | Default raw TCP transport |
| **XHTTP** | SplitHTTP / XHTTP transport |
| **WebSocket (WS)** | WebSocket transport |
| **gRPC** | gRPC transport |
| **HTTPUpgrade** | HTTPUpgrade transport |
| **KCP** | mKCP transport |
| **XDRIVE** | VLESS-specific transport |

> [!NOTE]
> Support for specific parameter combinations depends on the installed version's parser, editor UI, and bundled Xray-core version. For advanced or custom combinations, you can import a [Complete Xray JSON configuration](Routing-DNS-and-JSON#complete-xray-json-configurations).
