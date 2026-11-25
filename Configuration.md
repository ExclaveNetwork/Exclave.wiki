# Configuration

## Shadowsocks

[Shadowsocks Protocol](https://shadowsocks.org/doc/what-is-shadowsocks.html).

### AEAD ciphers

[AEAD ciphers](https://shadowsocks.org/doc/aead.html). `aes-128-gcm`, `aes-256-gcm`, `chacha20-poly1305`, and non-standard but de facto popular `aes-192-gcm` and `xchacha20-poly1305` are supported.

* In V2Ray and Xray, `chacha20-poly1305` is an alias of `chacha20-ietf-poly1305`. In fact, they are [different ciphers](https://github.com/shadowsocks/shadowsocks-org/issues/58) due to historical reason, and `chacha20-poly1305` is not supported by V2Ray.

### Stream ciphers

Some [stream ciphers](https://shadowsocks.org/doc/stream.html) are supported. [One-time authentication](https://web.archive.org/web/20160121075803/http://shadowsocks.org/en/spec/one-time-auth.html) (OTA) is not supported.

* An [active detection vulnerability](https://web.archive.org/web/20160829052958/https://github.com/breakwa11/shadowsocks-rss/issues/38) was discovered in stream ciphers and developers attempted to mitigate this issue with OTA, but introduced a new [active detection vulnerability](https://web.archive.org/web/20191002190325/https://printempw.github.io/why-do-shadowsocks-deprecate-ota/). Eventually, due to the lack of integrity protection, stream ciphers were deprecated and superseded by AEAD ciphers. Stream ciphers were even later discovered that attackers can [decrypt communications without knowing the password](https://github.com/edwardzpeng/shadowsocks).

### Cipher "none"

["No encryption" cipher](https://github.com/shadowsocks/shadowsocks-org/issues/161). It is usually called `none`, `plain` or `dummy`.

* There is no password, so the password can in fact be any string. Data is transmitted in clear text, thus it is for LAN use or testing purpose only, or it needs to be used together with SIP003 plugins with a secure channel or inside another secure channel.

### Plugin

[SIP003 Plugin](https://shadowsocks.org/doc/sip003.html).

* v2ray-plugin (a.k.a. v2ray) and simple-obfs (a.k.a. Simple obfuscation, its client is called "obfs-local" and its server is called "obfs-server") can be used without installing standalone plugins. You can install and use plugins designed for Shadowsocks Android. simple-obfs has been deprecated and superseded by v2ray-plugin. simple-obfs can be distinguished from normal HTTP/TLS services.
* [Proxying UDP](https://github.com/shadowsocks/shadowsocks-org/issues/180) is not supported. Plugins are not applied to UDP.
* Being consistent with the official implementation, v2ray-plugin uses `cloudfront.com` as `host` if not specified ([indeed](https://github.com/shadowsocks/v2ray-plugin/blob/e9af1cdd2549d528deb20a4ab8d61c5fbe51f306/main.go#L48)), but other software may not have this behavior or may have a different default value, and you may need to explicitly set host to the server address to connect to some servers.
* Being consistent with the official implementation, obfs-local uses `cloudfront.net` as `obfs-host` if not specified ([indeed](https://github.com/shadowsocks/simple-obfs/blob/486bebd9208539058e57e23a12f23103016e09b4/src/local.c#L1259)), but other software may not have this behavior or may have a different default value, and you may need to explicitly set host to the server address to connect to some servers.
* Although [`obfs-uri`](https://github.com/shadowsocks/simple-obfs/commit/b2a54b54372541c491cf18ae87761f20d80150a8) and [`http-method`](https://github.com/shadowsocks/simple-obfs/commit/f42ab1ebb0569211bc91b1ba9a520647f3c6e75b) parameters exist in the source code of obfs-local, it has never been released. Almost no software supports these parameters, and this software is no exception.
* To mitigate the issue of Go programs [unable to query DNS](https://github.com/golang/go/issues/8877) on Android when compiled without CGO enabled, V2Ray [hard-coded](https://github.com/v2fly/v2ray-core/blob/e880c61f86dd9098299ccf5ab6709a1896488226/transport/internet/system_dns_android.go#L11) DNS to 8.8.8.8 on Android (even when compiled with CGO enabled; this behavior has been removed in this software). If you need to use the standalone v2ray-plugin rather than the built-in v2ray-plugin, use the [version](https://github.com/ExclaveNetwork/v2ray-plugin-android/releases) with this issue solved instead of Shadowsocks' official version.
* Shadowsocks Android introduced a [significant change](https://github.com/shadowsocks/shadowsocks-android/commit/1dc60cbecc2f2544b0fec163103517a66303972e) in January 2026. For the method of excluding the traffic sent by a plugin from VPN, Shadowsocks Android removed the support of [`protect`](https://developer.android.com/reference/android/net/VpnService#protect(int)) in favor of [excluding the Shadowsocks Android app itself from VPN](https://developer.android.com/reference/android/net/VpnService.Builder#addDisallowedApplication(java.lang.String)). However, system stack technically can not excluding the Shadowsocks Android app itself from VPN. Since then, newly-developed plugins without `protect` support and updated plugins that have removed `protect` support may stop working under the system stack of this software.
* Although the QUIC transport in V2Ray 5.54.1 has changed the default ALPN to `h3` through breaking change, v2ray-plugin still keeps the original default ALPN (`h2` and `http/1.1`) because of the lack of update. For compatibility reason, this software also keeps the original default ALPN behavior. Modifying this behavior will result in a failure to connect.

### ReducedIvHeadEntropy

Remap the first 6 bytes of the IV to printable characters. Around 2022 to 2023, [this mechanism was reported](https://gfw.report/publications/usenixsecurity23/en/) exempted by the firewall in certain regions but it also creates extremely obvious characteristics. Do NOT abuse exemption mechanism if NOT backed into a corner. This is not part of the Shadowsocks protocol.

### Shadowsocks 2022

Cipher `2022-blake3-aes-128-gcm`, `2022-blake3-aes-256-gcm` and `2022-blake3-chacha20-poly1305`.

* Despite nominally recognized as [SIP022](https://shadowsocks.org/doc/sip022.html) and [SIP023](https://shadowsocks.org/doc/sip023.html) by Shadowsocks later, [Shadowsocks 2022](https://github.com/Shadowsocks-NET/shadowsocks-specs/blob/main/2022-1-shadowsocks-2022-edition.md) is a de facto independently-designed new protocol, rather than an improved or modified version of Shadowsocks, nor is it even the new ciphers for Shadowsocks.
* If [Extensible Identity Headers](https://github.com/Shadowsocks-NET/shadowsocks-specs/blob/main/2022-2-shadowsocks-2022-extensible-identity-headers.md) (EIH) is used, "password" is in the form of `iPSK0:iPSK1:... :iPSKn:uPSK`.

## Trojan

[Trojan Protocol](https://trojan-gfw.github.io/trojan/protocol). Use with TLS.

* The use of Trojan mixed with other various private protocols without changing the original protocol name invented by V2Ray and Xray is not part of Trojan.
* Known issue: If ALPN is unspecified or is an empty array, ALPN `h2` and `http/1.1` (rather than no ALPN) will be used. This may not be consistent with non-V2Ray/Xray implementations of Trojan. When uTLS is used, the ALPN of uTLS fingerprint will be used.

## VMess

Use alone with encryption, or use with TLS and/or "transport".

### Alter ID

[VMess AEAD header authentication](https://github.com/v2fly/v2fly-github-io/issues/20) is used when alter ID is 0. Legacy [VMess MD5 header authentication](https://www.v2fly.org/developer/protocols/vmess.html) is used when alter ID is not 0. In legacy VMess MD5 header authentication, the author claimed that the purpose of alter ID is "to further prevent detection, a user can generate multiple IDs based on the main ID" (it was later pointed out counterproductive).

* Not compatible with VMess MD5 header authentication with an alter ID of 0. Deprecated cipher `aes-128-cfb` is not supported.
* AEAD header authentication is for addressing some identified [security issues](https://github.com/v2ray/v2ray-core/issues/2523) of MD5 header authentication. The name or the version code of VMess does not differentiate between them, which creates semantic confusion.

### AuthenticatedLength/NoTerminatedSignal

These "experimental" options are intended to address some of the [shortcomings](https://github.com/v2fly/v2ray-core/pull/940) of the current VMess AEAD header authentication, but has never really been advanced since their invention.

* `AuthenticatedLength` is a breaking change incompatible with the current protocol.

### User ID

A UUID.

* If a string of "[UUID v5 mapping](https://github.com/XTLS/Xray-core/issues/158)" invented by Xray is filled, this software will convert it to a UUID of version 5. This is only treated as being compatible with non-standard behavior. sing-box and mihomo are also compatible with this non-standard behavior and allow input of strings of arbitrary length.

## VLESS

[VLESS Protocol](https://github.com/v2ray/v2ray-core/issues/2636). Use with TLS/REALITY and/or VLESS Encryption and/or "transport".

### Flow

[XTLS and Vision](https://github.com/XTLS/Xray-core/discussions/1295). It is claimed that it can "populate TLS handshakes and avoid nested encryption".

* Traffic to UDP port 443 is blocked when flow is `xtls-rprx-vision`, and not blocked when flow is `xtls-rprx-vision-udp443`. `xtls-rprx-vision` in sing-box and mihomo is corresponded to `xtls-rprx-vision-udp443` in Xray.
* Xray servers refuse to provide services for clients without XUDP enabled when flow is enabled, therefore XUDP is enforced enabled when flow is enabled.
* If encryption is not enabled, although Xray's XTLS (Vision) can't be used together with "transport". However, sing-box accidentally and mihomo intentially support XTLS (Vision) with WS or HTTPUpgrade. This software previously supported such a combination, but the support has been removed.
* This XTLS and the "[XTLS](https://github.com/XTLS/Go)" as in `xtls-rprx-origin/direct/splice` are two different protocols, but the protocol name was not changed, causing semantic confusion. The "XTLS" as in `xtls-rprx-origin/direct/splice` has long been removed by Xray and is not supported by this software.

### User ID

A UUID.

* If a string of "[UUID v5 mapping](https://github.com/XTLS/Xray-core/issues/158)" invented by Xray is filled, this software will convert it to a UUID of version 5. This is only treated as being compatible with non-standard behavior. sing-box and mihomo are also compatible with this non-standard behavior and allow input of strings of arbitrary length.
* New versions of Xray server do not require the seventh and eighth bytes of UUID to match, and use them for "[routing purpose](https://github.com/XTLS/Xray-core/commit/7f300dbf0c1d520cb6e03c6e88b9b727f6777fd4)". Third-party server implementations likely do not exhibit this behavior.

### Encryption

[VLESS Encryption](https://github.com/XTLS/Xray-core/pull/5067). If the value is `none`, no encryption is used. If the value starts with `x25519mlkem768plus`, X25519MLKEM768 will be used as the key exchange mechanism and the traffic will be encrypted with AEAD ciphers. This field also contains information such as appearance, RTT, paddings, X25519 public key, and MLKEM768 public keys.

## Hysteria 2

[Hysteria 2 Protocol](https://v2.hysteria.network/docs/developers/Protocol/). It uses HTTP/3 for authentication, and it uses QUIC stream to proxy TCP and QUIC datagram to proxy UDP.

* For upload and download, if upload bandwidth or download bandwidth is set, it uses Brutal "congestion control" to rob bandwidth in a way that does not comply with QUIC congestion control (unless the server disallows). Do not set upload bandwidth and download bandwidth to use New Reno congestion control (quic-go bundled) or BBR v1 congestion control (Hysteria 2 modified version) rather than the bandwidth-robbing Brutal "congestion control".
* BBR v1 congestion control completely ignores packet loss mechanisms after a specific bandwidth is detected, and leads to serious fairness issues as well (no matter it is configured as "conservative", "standard" or "aggressive", these vocabularies are invented by Hysteria 2 rather than BBR). This has been effectively resolved in BBR v2 and BBR v3, but the BBR used in Hysteria 2 is BBR v1.
* If you use "userpass" authentication in the official Hysteria2 server, the "password" format is `username:password`. Username containing a colon does not work. Because of historical reason, old versions of official Hysteria2 server does not support username with Unicode uppercase letters, and new versions of official Hysteria2 server [convert username to Unicode lowercase](https://github.com/apernet/hysteria/commit/e1df8aa4e2aa0100cd46790afbbb0788e0d741f5). Third-party server implementations likely do not exhibit this behavior.
* When `ignore_client_bandwidth` is enabled and download bandwidth is configured, sing-box server enforces the client to set download bandwidth to use Brutal. You need to configure download bandwidth for the client yourself.
* OmitMaxDatagramFrameSize: Do not add `max_datagram_frame_size` parameter to QUIC Client Hello. Hysteria 2 mimics itself as HTTP/3, but it proxies UDP with QUIC datagram, which will add a cleartext `max_datagram_frame_size` parameter to QUIC Client Hello. The existance of this parameter or its special value may make it different from a normal quic-go QUIC Client Hello. The new versions of the official Hysteria 2 implementation hackily modified QUIC, does not send `max_datagram_frame_size` but is still able to use QUIC datagram. This is a breaking change and does not comply with QUIC datagram specification. If the Hysteria 2 server does not support this change, UDP will be unusable.
* Chrome parrot: Imitate the QUIC Client Hello of Chrome with the help of uTLS. Chrome always advertises `max_datagram_frame_size`, so OmitMaxDatagramFrameSize is always disabled to match Chrome's behavior. This helps circumvent censorship of QUIC Client Hello fingerprinting, but also exposes some additional patterns because of parroting (as [*The Parrot is Dead*](https://people.cs.umass.edu/~amir/papers/parrot.pdf)). Do not use if the fingerprint of quic-go is not blocked, and do not rely on it as a long-term solution if you have to use it.

The negotiation process of congestion control and bandwidth:
```
For client upload (i.e. server download):
- The server enables ignoreClientBandwidth: Client-configured BBR or Reno is used.
- The server does not enable ignoreClientBandwidth:
  - The client does not set upload bandwidth: Client-configured BBR or Reno is used.
  - The client sets upload bandwidth and the server does not set download bandwidth: Brutal is used, and the client's upload bandwidth is used.
  - The client sets upload bandwidth and the server sets download bandwidth: Brutal is used, and the lower value between the client's upload bandwidth and the server's download bandwidth is used.

For server upload (i.e. client download):
- The server enables ignoreClientBandwidth: Server-configured BBR or Reno is used.
- The server does not enable ignoreClientBandwidth:
  - The client does not set download bandwidth: Server-configured BBR or Reno is used.
  - The client sets download bandwidth and the server does not set upload bandwidth: Brutal is used, and the client's download bandwidth is used.
  - The client sets download bandwidth and the server sets upload bandwidth: Brutal is used, and the lower value between the client's download bandwidth and the server's upload bandwidth is used.
```
This is the negotiation process for the official and most third-party implementations of Hysteria 2 and Brutal; however, this does not mean some other Hysteria 2 and/or Brutal implementations adhere to this process.

### Obfuscation

Obfuscation is for changing the traffic pattern only and is not for the security purposes. It is incompatible with the original Hysteria 2 protocol if obfuscation is enabled.

* "Salamander": scramble every packet into random bytes.
* "Gecko": fragment and pad QUIC handshake on top of Salamander.

If "Obfuscation password" is provided, [Salamander Obfuscation](https://v2.hysteria.network/docs/advanced/Full-Client-Config/#obfuscation) is enabled and traffic is obfuscated as "UDP packets with no pattern". Not compatible with the original Hysteria 2 protocol.

### Port hopping

Change source port and destination port regularly. It does not cause any data loss or disconnection thanks to QUIC connection ID.

* [Port hopping](https://v2.hysteria.network/docs/advanced/Port-Hopping/) might help mitigate ISP QoS for UDP, if you must use it that way. Would create more patterns for censors.
* The format of server port:
  * Multiple individual ports: `1234,5678,9012`
  * A range of ports: `20000-50000`
  * A combination of both: `1234,5000-6000,7044,8000-9000`

## AnyTLS

[AnyTLS Protocol](https://github.com/anytls/anytls-go/blob/main/docs/protocol.md) v2. A proxy protocol that "attempts to mitigating the nested TLS handshake fingerprint (TLS in TLS) issue". It has "flexible packet-splitting and filling strategy" and "connection reuse to reduce proxy latency".

* AnyTLS is designed to be used with TLS. Although the method of using with REALITY promoted by some network celebrities is accidentally supported by sing-box, it is not part of AnyTLS.
* Known issue: If ALPN is unspecified or is an empty array, ALPN `h2` and `http/1.1` (rather than no ALPN) will be used. This may not be consistent with other implementations of AnyTLS. When uTLS is used, the ALPN of uTLS fingerprint will be used.

## NaïveProxy

[NaïveProxy](https://github.com/klzgrad/naiveproxy). An HTTP/2 CONNECT tunnel or HTTP/3 CONNECT tunnel that reuses Chromium's network stack, multiplexes traffic by HTTP/2 or HTTP/3, and enables length padding through negotiation.

* Installing a standalone plugin is required. Please direct to [NaïveProxy project](https://github.com/klzgrad/naiveproxy/releases) and download the NaïveProxy Plugin for SagerNet derivatives distributed by NaïveProxy project.
* The format of extra headers:
  ```
  Key1: value1
  Key2: value2
  ```
  The app will replace LF (`\n`) by CRLF (`\r\n`) automatically.
* Proxying UDP is not supported.

## mieru

[mieru](https://github.com/enfein/mieru) version 3. A proxy protocol with random (or custom) traffic pattern, and with multiplexing, random padding and replay protection. "mieru" is the name of its client. Its server is called "mita".

* "Server port" will be ignored if "server port range" is not empty. A port within the port range is selected randomly.
* The format of port range:
  ```
  1037-1137
  1237-1337
  ```
* Protocol "TCP" uses TCP to transmit both TCP and UDP. Protocol "UDP" uses a custom reliable UDP protocol to transmit both TCP and UDP.
* Traffic pattern: Unfortunately this field is a Base64-encoded protobuf message. Please refer to [mieru's documentation](https://github.com/enfein/mieru/blob/v3.28.0/docs/traffic-pattern.md#viewing-and-exporting) for instructions on how to generate it.

## TUIC

[TUIC Protocol](https://github.com/tuic-protocol/tuic/blob/master/SPEC.md), version 5. It uses QUIC stream to proxy TCP, and QUIC stream (UDP relay mode `quic`, but a separate stream for each UDP packet) or QUIC datagram (UDP relay mode `native`) to proxy UDP.

* If not specified, the client and server of the original official implementation of TUIC and its derivatives do not use ALPN, but the client and server of mihomo use ALPN `h3`. You need to explicitly set ALPN to `h3` to connect to a mihomo server.
* It is "[highly recommended](https://github.com/tuic-protocol/tuic/blob/0acf4844c46e63b83eab3e58069fe8c060509974/tuic-client/README.md?plain=1#L75)" to disable "zero-RTT handshake" as it is vulnerable to replay attacks. This does impact much on the performance.
* Due to the flawed authentication mechanism, this protocol has several [active detection issues](https://github.com/tuic-protocol/tuic/issues/67#issuecomment-1196862427), which can be accurately distinguished from normal QUIC on server side.
* Disable SNI: The "SNI" in this software in fact means "ServerName". If "disable SNI" is enabled, SNI will not be sent but "ServerName" will still be used for certificate verification. The behavior of "disable SNI" in different TUIC implementations may vary.

## Juicity

[Juicity Protocol](https://github.com/juicity/juicity/blob/main/docs/spec_en.md). It uses QUIC stream to proxy both TCP and UDP.

* This protocol has [active detection issues](https://github.com/tuic-protocol/tuic/issues/67#issuecomment-1196862427) consistent with TUIC, which can be accurately distinguished from normal QUIC on server side.

## SOCKS

[SOCKS4](https://www.openssh.org/txt/socks4.protocol) proxy (CONNECT), [SOCKS4A](https://www.openssh.org/txt/socks4a.protocol) proxy (CONNECT) and [SOCKS5](https://datatracker.ietf.org/doc/html/rfc1928) proxy (CONNECT and UDP ASSOCIATE).

* SOCKS5 supports no authentication and [username/password authentication](https://datatracker.ietf.org/doc/html/rfc1929). SOCKS4 and SOCKS4A support no authentication and username authentication. BIND is not supported.

## HTTP

[HTTP/1.1 CONNECT](https://datatracker.ietf.org/doc/html/rfc7231#section-4.3.6) tunnel, and HTTP/1.1 CONNECT tunnel with TLS. [HTTP/2 CONNECT](https://datatracker.ietf.org/doc/html/rfc9113#section-8.5) tunnel will be used if TLS is enabled and ALPN negotiates `h2`.

* ['Basic' authentication](https://datatracker.ietf.org/doc/html/rfc7617) is supported. Since Version 0.17.58, proxying UDP through [CONNECT-UDP](https://datatracker.ietf.org/doc/html/rfc9298) is supported (the Capsule Protocol is used to carry HTTP Datagrams).
* V2Ray and Xray (as a HTTP CONNECT tunnel server) don't support HTTP/2, but includes ALPN `h2` in negotiation, causing clients fail to connect when ALPN `h2` is negotiated. Set the ALPN of client to `http/1.1` to avoid this.

## HTTP/3

[HTTP/3 CONNECT](https://datatracker.ietf.org/doc/html/rfc9114#section-4.4) tunnel.

* ['Basic' authentication](https://datatracker.ietf.org/doc/html/rfc7617) is supported. Since Version 0.17.58, proxying UDP through [CONNECT-UDP](https://datatracker.ietf.org/doc/html/rfc9298) is supported (QUIC datagram will be used to carry HTTP Datagrams if the server supports QUIC datagram, otherwise the Capsule Protocol will be used).

### TrustTunnel

[TrustTunnel](https://github.com/TrustTunnel/TrustTunnel/blob/65f55524c800051df8bd66b1874982234451a031/PROTOCOL.md) Protocol. This is in fact a proxy protocol, rather than a so-called "VPN protocol" as its developer claims.

* For TCP, it is basically a standard HTTP/2 CONNECT tunnel or HTTP/3 CONNECT tunnel. For UDP, it uses a private UDP over TCP magic address protocol.
* Its private ICMP echo over TCP magic address protocol and private health-check over TCP magic address protocol are not implemented by this software.

## SSH

[SSH-2 dynamic port forwarding](https://datatracker.ietf.org/doc/html/rfc4254#section-7.2). password authentication and public key authentication are supported.

* This protocol does not support proxying UDP traffic. Those SSH forks with private UDP protocol support and without changing the name are not part of SSH.
* The private key of public key authentication is in PEM format or OpenSSH format.
* The format of host key: one per line. Example:
  ```
  ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
  ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCj7ndNxQowgcQnjshcLrqPEiiphnt+VTTvDP6mHBL9j1aNUkY4Ue1gvwnGLVlOhGeYrnZaMgRK6+PKCUXaDbC7qtbW8gIkhL7aGCsOr/C56SJMy/BCZfxd1nWzAOxSDPgVsmerOBYfNqltV9/hWCqBywINIR+5dIg6JTJ72pcEpEjcYgXkE2YEFXV1JHnsKgbLWNlhScqb2UmyRkQyytRLtL+38TGxkxCflmO+5Z8CSSNY7GidjMIZ7Q4zMjA2n1nGrlTDkzwDCsw+wqFPGQA179cnfGWOWRVruj16z6XyvxvjJwbz0wQZ75XK5tKSb7FNyeIEs4TT4jk+S4dhPeAUC5y+bDYirYgM4GC7uEnztnZyaVWQ7B381AK4Qdrwt51ZqExKbQpTUNn+EjqoTwvqNj4kqx5QUCI0ThS/YkOxJCXmPUWZbhjpCg56i+2aB6CmK2JGhn57K5mj0MNdBXA4/WnwH6XoPWJzK5Nyu2zB3nAZp+S5hpQs+p1vN1/wsjk=
  ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBEmKSENjQEezOmxkZMy7opKgwFB9nkt5YRrYMjNuG5N87uRgg6CLrbo5wAdT/y6v0mKV0U2w0WZ2YB/++Tpockg=
  ```
* Keepalive interval: Keepalive a private extension invented by OpenSSH (keepalive@openssh.com), but it has been widely adapted. SSH servers without the support of this extension may report errors.

## WireGuard

User-space [WireGuard](https://www.wireguard.com/papers/wireguard.pdf) used as a proxy (TCP and UDP) rather than a VPN.

* This protocol is a VPN protocol rather than a proxy protocol, and is not designed for bypassing firewalls. It is not the main function of this software. Since it requires userspace conversion from the network layer to the transport layer and then to the network layer, it is only barely working in this software, please do not complain about its poor performance.
* The format of "Local address": one per line.
* The format of "Reserve" field : `0,0,0` (or Base64 format: `AAAA`). "Reserve field" is used for Cloudflare WARP (usually obtained through abusive methods).
* Xray supports leaving local address blank and using non-standard WireGuard key pairs that are not supported by other software. These are not supported by this software, and you need to resolve this compatibility issue yourself.

## MASQUE (CONNECT-IP)

[CONNECT-IP](https://www.rfc-editor.org/info/rfc9484/) Protocol used as a proxy (TCP and UDP) rather than a VPN. It uses  HTTP Datagrams to carry IP packets. This protocol is part of the [MASQUE](https://datatracker.ietf.org/wg/masque/documents/) protocol family, and in many contexts, it is referred to directly as MASQUE.

* If the option "HTTP/3" is enabled, HTTP/3 will be used. Otherwise, HTTP/2 or HTTP/1.1 will be used depending on the negotiated ALPN.
* For HTTP/1.1 and HTTP/2, the Capsule Protocol is used; for HTTP/3，QUIC datagram will be used if available, otherwise the Capsule Protocol will be used.
* This protocol is a VPN protocol rather than a proxy protocol. Since it requires userspace conversion from the network layer to the transport layer and then to the network layer, it is only barely working in this software, please do not complain about its poor performance.
* This protocol did not define a standard authentication mechanism. Common authentication mechanism in use includes Basic Authentication (HTTP Authorization header) and mTLS.

## ShadowTLS

This software has removed the support of this protocol.

~~ShadowTLS [v2](https://github.com/ihciah/shadow-tls/blob/master/docs/protocol-en.md) and [v3](https://github.com/ihciah/shadow-tls/blob/master/docs/protocol-v3-en.md). Yet another protocol that bahaves as if it [performs a TLS handshake with a legit website](https://www.ihcblog.com/a-better-tls-obfs-proxy/). Some target websites will treat this behavior as harassment.~~

* ~~This protocol does not support proxying UDP traffic.~~
* ~~It is not a complete protocol that can be used independently. The usual usage to construct a proxy chain with protocols like Shadowsocks.~~
* ~~This protocol can be [distinguished from normal TLS](https://github.com/ban6cat6/aparecium) on server side.~~
* ~~ShadowTLS v2 does not support X25519MLKEM768 TLS key share.~~

## ShadowQUIC

A QUIC-like [protocol](https://github.com/spongebob888/shadowquic/blob/main/PROTOCOL.pdf) that bahaves as if it performs a QUIC handshake with a legit website. The variant of the commonly-known "stealing the certificate" in QUIC.

* [JLS](https://github.com/JimmyHuang454/JLS) is used to bahave as if it performs a QUIC handshake with a legit website.
* There is no plan to implement SunnyQUIC, the "twin procotol" of ShadowQUIC. It is yet another protocol with the same [active detection issues](https://github.com/tuic-protocol/tuic/issues/67#issuecomment-1196862427) as TUIC.

## Snell

Snell Protocol <sup>[[1]](https://nssurge.com/blog/snell-v6/) [[2]](https://kb.nssurge.com/surge-knowledge-base/release-notes/snell)</sup> v4 and v6.

* This protocol is closed-source and does not publish the specification to the public. It is re-implemented through reverse engineering by third parties. Therefore, if there are bugs in the software's support for this protocol, do not expect a timely fix.
* Snell v4 client can connect to a Snell v5 server, but it does not implement the Snell v5 QUIC Proxy Mode.

## ShadowsocksR

A fork of Shadowsocks with various obfuscation header added in early years.

* The "protocol" and "obfuscation"<sup>[[1]](https://web.archive.org/web/20170421002022/https://github.com/breakwa11/shadowsocks-rss/blob/master/ssr.md) [[2]](https://github.com/shadowsocksr-rm/shadowsocks-rss/blob/ce26799c384ca46fa9dfc2103445fee2666cab93/ssr.md)</sup> supported by this software is the same as those in Clash. It is supported by this software only because it is supported by SagerNet.
* This protocol is obsolete and not censorship-resistant at all. 
* `tls1.2_ticket_auth` is an alias of `tls1.2_ticket_fastauth` in Clash.

## Mux.Cool

TCP multiplexing. It is called "Mux" in V2Ray. It is actually a private protocol named [Mux.Cool](https://www.v2fly.org/developer/protocols/muxcool.html) invented by V2Ray that carries other proxy protocols, and is not part of Shadowsocks, Trojan, etc.

* It is incompatible with and not related to other popular multiplexing protocols (e.g. sing-mux, Smux).
* Mux.Cool operates on UDP in the form of "UDP over TCP".
* Mux.Cool operates via a magic address (domain name [`v1.mux.cool`](https://github.com/v2fly/v2ray-core/blob/1cf24f44b4f984a98616bf037a4555fc595cbb80/common/mux/client.go#L189)) for protocols other than VMess and VLESS; for VMess and VLESS, dedicated fields are used (however, the magic address is used for internal communication and cannot be used as destination address). `mux.cool` is an existing real domain name rather than a reserved one. While it appears to be controlled by V2Fly members and not used, this will not always be true and could cause issues if it is actually used in the future.
* What's worse, this protocol was forked by Xray and became part of XUDP and became mandatory in XTLS, and the magic address remains unchanged.

## PacketEncoding

* Due to protocol design flaw, for VMess, VLESS and Mux.Cool, only the first packet of a UDP socket can carry the destination address because of design flaw. Some sub-protocols (i.e. "XUDP" and "Packet") that are not forward-compatible are needed to carry the destination address in each and every packets correctly. These sub-protocols are not part of the original protocols.
  * Other correctly-designed protocols (e.g. Shadowsocks, Trojan, SOCKS, etc.) do not have this protocol design flaw and do not need "packetEncoding".

* Due to infrastructure design flaw, even correctly-designed protocols are also affected by the above issue in V2Ray and Xray.
  * V2Ray internally optionally applies "packetEncoding" to these protocols to "solve" this infrastructure design flaw, and makes domain-based or IP-based or port-based routing rules ineffective for traffic with "packetEncoding" enabled.
  * This software “solves” this infrastructure design flaw by using an approach similar to of Xray rather than use the approach of V2Ray, thus "packetEncoding" setting does not exist in such protocols.

* **XUDP**: [Seen in Xray](https://github.com/XTLS/Xray-core/discussions/252). It is hackily modified from Mux.Cool.
  * ["Global ID" and "UoT Migration"](https://github.com/XTLS/Xray-core/commit/be23d5d3b741268ef86f27dfcb06389e97447e87) is not supported.
  * Magic address `v1.mux.cool` is used for internal communication, and therefore the magic address can'e be used as destination address.
  * Xray enforces XUDP in many ways, so some software uses XUDP for VLESS-related protocols, even if not explicitly set.

* **Packet (PacketAddr)**: [Seen in V2Ray](https://github.com/v2fly/v2ray-core/pull/1507). It is a magic address protocol.
  * The destination address only supports IPv4 and IPv6. It is impossible to use domain name as the destination address without extending the current sub-protocol. This software does not apply this sub-protocol when the destination address of UDP is a domain name.

## Transport

"Transport" (a.k.a. "network", "transport protocol", "transport layer", "transport layer protocol", "underlying transport", "underlying transport protocol" and "V2Ray transport", etc.) is in fact a bunch of additional private protocols riddled with undocumented behaviors invented by V2Ray and Xray to carry other proxy protocols. They are not part of the original protocols (e.g. Trojan and Shadowsocks) and they have contaminated the name and specification of other protocols.

* These "transports" only have TCP forwarding semantics and do not have proxy semantics, and therefore need to be used with other proxy protocols. These "transports" are not applied to proxy protocols' UDP (e.g. SOCKS5 UDP and Shadowsocks UDP).
* Not all permutations of proxy protocols and "transports" are valid.
* Do NOT use CDN-abusing protocols if NOT backed into a corner.
* What's worse, in addition to "transport", Xray invented "finalmask", which can be infinitely nested and applied to TCP and UDP, to further contaminate the name and specification of the protocols. This software does not support "finalmask".

### TCP (No transport)

The confusing name "TCP" actually means no additional "transport" is attached. Also known as "RAW" in Xray.

#### HTTP obfuscation

"TCP transport" has an additional "header obfuscation" setting, which allows you to append some HTTP headers and camouflage it as HTTP, but it is not compatible with the original "TCP transport".

* The format of host and path: one per line. In V2ray, if host is not specified, `www.baidu.com` and `www.bing.com` will be used ([indeed](https://github.com/v2fly/v2ray-core/blob/143b1c86ff3388289a116c57ec60ad220771c4d6/infra/conf/v4/transport_authenticators.go#L82)). If multiple hosts are specified, a random one will be used. Non-V2Ray/Xray may not have this behavior or may have different default values.
* This is called "HTTP transport" in Clash/mihomo. In sing-box, this is "HTTP transport" without TLS.
* HTTP obfuscation can be [easily distinguished](https://github.com/v2ray/v2ray-core/issues/2537) from normal HTTP(S) services.

### KCP

Also known as "mKCP". It is actually a [private protocol](https://www.v2fly.org/developer/protocols/mkcp.html) hackily modified from [KCP](https://github.com/skywind3000/kcp) and incompatible with KCP. Rob bandwidth by [sending packets violently](https://github.com/v2fly/v2ray-core/pull/168).

* If seed is specified, traffic will be obfuscated using XOR, which has been proven to be [accurately identifiable](https://github.com/v2ray/v2ray-core/issues/2530). If seed is specified, traffic will be obfuscated using the AES-128-GCM algorithm. Seed cannot be used to ensure the security of communication content.
* "Obfuscation header type" is basically some poor quality obfuscations that are not censorship-resistant.
* Xray made breaking changes, split XOR obfuscation and AES-128-GCM obfuscation out of KCP, leading to the emergence of a KCP transport that neither uses XOR obfuscation nor uses AES-128-GCM obfuscation and a KCP transport that uses AES-128-GCM obfuscation with empty password. They are incompatible with the original KCP transport and they are not supported by this software.


### WS

Also known as "WebSocket". It is actually a private protocol based on WebSocket. It is usually used for abusing Cloudflare CDN.

* It has additional "early data" settings for "RTT reduction".
* If "early data header name" is empty, early data is appended to path (invented by V2Ray, not supported by Xray).
* If "early data header name" is not empty, early data is appended to header (invented by Xray, which uses an early data header name of `Sec-WebSocket-Protocol`; V2Ray supports customize early data header name).
* Xray uses max early data as part of path (`?ed=[number]`) rather than use a new field. This is not supported by this software and you need to remove the `?ed=[number]` part of the path and correctly fill in "max early data" and "early data header name".
* If host is not specified but SNI is specified, Xray uses SNI rather than server address as the host. You need to resolve this compatibility issue yourself.
* Xray ignores the ALPN set by the user and always uses `http/1.1` as the ALPN. You need to resolve this compatibility issue yourself. This protocol does not support so-called "WebSocket over HTTP/2" or "WebSocket over HTTP/3".
* Browser forwarding: Use Android System WebView to forward WebSocket to achieve the goal of "using browser fingerprint".
  * If you use a custom config, you need to connect with a browser yourself and exclude the browser from per-app VPN.
  * Please download `v2ray-extra.zip` from [v2ray-core](https://github.com/v2fly/v2ray-core/releases) and put `index.html` and `index.js` into `Android/data/[package name]/files`, or import them as route assets.
  * It is only considered as a proof of concept by this software. It does not function correctly on system stack, and the user experience may be very poor.

### HTTP

Also known as "H2". This confusing name actually means HTTP/2.

* The format of host: one per line. In V2Ray, if a client does not specify the host, [`www.example.com`](https://github.com/v2fly/v2ray-core/blob/143b1c86ff3388289a116c57ec60ad220771c4d6/transport/internet/http/config.go#L13) will be used; if a client specifies multiple hosts, a random one will be used; any client hosts will be accepted if a server does not specify the host, otherwise the client host must be one of the server hosts.
* In V2Ray, the validation of path is in fact not an exact match. A client can in fact append an arbitrary suffix to the path and the server will still accept it.
* This is called "H2 transport" in Clash/mihomo. In sing-box, this is "HTTP transport" with TLS.
* An "HTTP transport" that used HTTP/3 has ever existed in Xray but was later removed. This software does not support it.

### QUIC

It is actually a private protocol based on QUIC.

* ~~If ALPN is not specified, `h2`, `http/1.1` are used as the ALPN ([indeed](https://github.com/v2fly/v2ray-core/blob/143b1c86ff3388289a116c57ec60ad220771c4d6/transport/internet/tls/config.go#L261)). You need to explicitly set ALPN `h3` to connect to a sing-box server. Changing this behavior will cause failed ALPN negotiation with origin V2Ray.~~ Since 5.54.1, V2Ray has changed the default ALPN to `h3`; Since 0.17.58, this software has also changed the default ALPN to `h3`.
* If TLS is not enabled, a self-signed certificate will be issued and TLS will be enabled with `quic.internal.v2fly.org` as the SNI, rather than exit with errors. Other implementations likely do not have such a weird behavior.
* "QUIC encryption" is basically pointless duplicate encryption.
* "Obfuscation header type" is basically some poor quality obfuscations that are not censorship-resistant.

### GRPC

Also known as "GUN". Derived from [a PoC with the same name to abuse CDN with gRPC](https://github.com/Qv2ray/gun). It is actually a private protocol based on gRPC. It is usually used for abusing Cloudflare CDN.

* It is [not recommended](https://www.v2fly.org/config/transport/grpc.html#grpcobject) to use characters other than `A-Z`, `a-z`, `0-9`, `_` and `.` in "service name".
* Xray made breaking changes, uses URL-escaped service name, and uses service name starting with "/") to indicate custom path. Enabling "gRPC service name compatibility" will make such a service name compatible with Xray and break the compatibility with non-Xray.
* Xray made breaking changes and invented "multi mode" which is incompatible with the original protocol. Enable "multi mode" to connect to such a Xray server. Server name is always compatible with Xray if "multi mode" is enabled.
* Other breaking changes made by Xray are not supported.

### HTTPUpgrade

Derived from [Tor pluggable transport "WebTunnel"](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/webtunnel) (or the opposite). It is designed to mislead Cloudflare into thinking it is WebSocket and abuse Cloudflare CDN.

* Xray uses `?ed=[number]` as part of path (rather than use a new field) to indicate that "0-RTT" should be used. You need to remove the `?ed=[number]` part of the path.
* V2Ray additionally supports setting "early data" to achieve the goal of "RTT reduction". Early data is used as a header.
* If Host is not specified but SNI is specified, Xray uses SNI rather than server address as Host. You need to resolve this compatibility issue yourself.
* Xray ignores the ALPN set by the user and always uses `http/1.1` as the ALPN. You need to resolve this compatibility issue yourself.

### Meek

Derived from [Tor pluggable transport "meek"](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/meek) and can be used for [domain fronting](https://en.wikipedia.org/wiki/Domain_fronting). Its speed is limited. It is designed to encapsulate traffic into HTTP/1.1 GET/POST communications to abuse almost any CDN.

### XHTTP

Previously known as "[SplitHTTP](https://github.com/XTLS/Xray-core/discussions/4113)". It is designed to encapsulate uplink traffic into HTTP POST requests and encapsulate downlink traffic into stream-style HTTP GET requests. It uses packet-style uplink (`packet-up`) to abuse almost any CDN, and stream-style uplink (`stream-up` and `stream-one`) to abuse Cloudflare CDN.

* The choice of HTTP/1.1, HTTP/2, or HTTP/3 is determined by a combination of factors, such as ALPN (user-specified rather than negotiated), whether TLS is enabled, and whether REALITY is enabled.
* `stream-up` and `stream-one` will add gRPC header to mislead Cloudflare into thinking it is gRPC in order to facilitate abusing Cloudflare CDN. `stream-one` is an incompatible fork of "HTTP transport".
* Because Xray often makes breaking changes to this protocol, if this software is not updated (or you are using an older version of this software), you may not be able to connect to a newer version of Xray server.
* A client with Mux enabled is not accepted by an Xray XHTTP server. So do not enable Mux on client side when using this protocol.
* To prevent Xray servers from providing differentiated treatment or even refusing to provide services for non-Xray clients, this software partially supports the `extra` parameter that is used by the server to restrict the behavior of the client. Features like upstream/downstream separation, etc. that do not affect the ability to connect to the server are not supported by this software. (Upstream/downstream seperation besides sockopt is supported in custom config, but you can not simply copying Xray's `extra` without modification.)
* Browser forwarding (browser dialer): Use Android System WebView to forward HTTP to achieve the goal of "using browser fingerprint".
  * If you use a custom config, you need to connect to a browser yourself and exclude the browser from per-app VPN.
  * Most of the TLS parameters are ignored (see [Xray documentation](https://xtls.github.io/config/features/browser_dialer.html) for details).
  * It is only considered as a proof of concept by this software. It does not function correctly on system stack, and the user experience may be very poor.

### Mekya

May be a typo of [Mekya](https://github.com/v2fly/v2ray-core/pull/3120) or the opposite. A blend of meek and KCP. Designed to abuse almost all CDNs and rob bandwidth by sending packets violently.

### Hysteria2

Also known as "hy2". Use part of Hysteria 2 and its QUIC library as a "transport". In Xray, it is referred to as "Hysteria".

* For upload and download, if upload bandwidth or download bandwidth is set, it uses Brutal "congestion control" to rob bandwidth in a way that does not comply with QUIC congestion control (unless the server disallows). Do not set upload bandwidth and download bandwidth to use Reno congestion control (quic-go bundled) or BBR v1 congestion control (Hysteria 2 modified version) rather than the bandwidth-robbing Brutal "congestion control".
* BBR v1 congestion control completely ignores packet loss mechanisms after a specific bandwidth is detected, and leads to serious fairness issues as well. This has been effectively resolved in BBR v2 and BBR v3, but the BBR version used in Hysteria 2 is BBR v1.
* Chrome parrot: Initate the QUIC Client Hello of Chrome. This helps circumvent censorship of QUIC Client Hello fingerprinting, but also exposes some additional patterns because of parroting (as [*The Parrot is Dead*](https://people.cs.umass.edu/~amir/papers/parrot.pdf)). Do not use if the fingerprint of quic-go is not blocked, and do not rely on it as a long-term solution if you have to use it.

### TLS

* **SNI**: Server Name Indication. If empty, server address will be used.
  * This field in fact means the "[ServerName](https://pkg.go.dev/crypto/tls#Config)" in Go TLS or uTLS, which is not equal to SNI. If "ServerName" is a domain name, it will be used for certificate verification and used as the SNI. If "ServerName" is an IP address, it will be used for certificate verification and SNI will not be sent.
* **ALPN**: Application Layer Protocol Negotiation. Format: one per line.
  * V2Ray's default ALPN behavior (if ALPN is not specified or is an empty array) is chaotic, you may need to set the appropriate ALPN.
* **Skip certificate verification**: Known as "allow insecure" in V2Ray. Enabling this option without deploying other security measures leads to the success of man-in-the-middle attacks. **Do NOT enable unless you know what you are doing.**
* **Certificate**: Fill in the CA certificate text in PEM format. Do not use system root certificate list and only trust the specified certificate.
* **Pinned certificate/certificate public key/certificate chain SHA256**:
  * If used without "skip certificate verification", the certificate hash value will be verified in addition to the regular certificate verification.
  * If used with "skip certificate verification", the regular certificate verification will be skipped, and the certificate hash values will be verified.
  * **Pinned certificate SHA-256**: The more common "certificate SHA-256 fingerprint" format (hex encoding), similar to certificate pinning. The value of this field can be obtained by `openssl x509 -in <cert.pem> -noout -fingerprint -sha256` (with all colons removed).
  * **Pinned certificate public key SHA-256**: The more common "certificate public key SHA-256 fingerprint" format (Base64 encoding), similar to SPKI pinning. The value of this field can be obtained by `openssl x509 -in <cert.pem> -pubkey -noout | openssl dgst -sha256 -binary | openssl enc -base64`.
  * **Pinned certificate chain SHA-256**: A private format (Base64 encoding) of certificate chain fingerprint invented by V2Ray. The value of this field can be obtained by `v2ray tls certChainHash --cert <cert.pem>`.
  * If the certificate itself is untrusted or invalid, they needs to be used together with "skip certificate verification". When using "pinned certificate/certificate public key/certificate chain SHA-256", even if a user does not enable "skip certificate verification", some proxy software will still in fact disables (the regular) certificate verification for them <sup>[[1]](https://github.com/MetaCubeX/mihomo/blob/e26714a181ac0e2fa803453c0a8e9a9ce94e31cb/component/ca/config.go#L116) [[2]](https://github.com/SagerNet/sing-box/blob/fea6299fa79f19ccdf2b761069c1ae6032c32b12/common/tls/std_client.go#L141) [[3]](https://github.com/XTLS/Xray-core/blob/6e3322d219140a025285ded1114fe17a5edb74d8/transport/internet/tls/config.go#L401)</sup>, causing some users mistakenly think they can use invalid certificates without disabling the regular certificate verification. In this software, using "pinned certificate/certificate public key/certificate chain SHA-256" with "skip certificate verification" only implies skipping the regular certificate verification and comparing the hash values directly, and does not imply the absence of certificate verification measures.
  * "Pinned certificate SHA-256" and "pinned certificate public key SHA-256" usually means pinning the leaf certificate. However, some popular proxy software allow it to be used as pinning CA certificate. ~~This software is not compatible with such behavior.~~ This software has been compatible with such behavior since 0.17.47-beta.1, but doing so is for interoperability only and please do not rely on it.
  * These options are only for the compatibility with other proxy software. Supporting these custom authentication logic with similar purpose is bad. It is only because they are not convertable, some servers are unwilling to configure them well, and one can only connect to the server insecurely without them.
* **mTLS**: Mutual TLS. Fill in the certificate text in PEM format and the certificate private key text in PEM format. Some popular proxy software can configure the server into requiring the client to provide a certificate for mutual verification, but this in fact leads to incompatibility with the original protocol and breaks interoperability among various implementations. Supporting mTLS is only for the compatibility with other proxy software.
* **uTLS fingerprint**: Use [uTLS](https://github.com/refraction-networking/utls) library to imitate the TLS Client Hello of some popular browsers.
  * This helps circumvent censorship of TLS Client Hello fingerprinting, but also exposes some additional patterns because of parroting (as [*The Parrot is Dead*](https://people.cs.umass.edu/~amir/papers/parrot.pdf)). Do not use if the fingerprint of Go is not blocked, and do not rely on it as a long-term solution if you have to use it. Use NaïveProxy instead of uTLS for a relatively realistic browser imitation.
  * As of 2026, uTLS has frequently been found failing to mimic the browsers. In 2026, due to the lack of maintenance, almost all uTLS fingerprints are outdated browser versions; As of 2026, uTLS includes a large number of extensions that are declared solely to mimic a browser but are not actually implemented; if any of these extensions are negotiated, the communication will fail.
  * Unavailable for QUIC-based protocols.
* **ECHConfigList**: Fill it with ECHConfigList in Base64 format to enable Encrypted Client Hello. If ECH is enabled but ECHConfigList is not filled, it will query the DNS HTTPS record of ECHQueryName or SNI (if ECHQueryName is empty) or domain name in server address (if both ECHQueryName and SNI are empty) to obtain ECHConfigList. If obtaining ECHConfigList fails, connection will be terminated.
* ServerNameToVerify: If "ServerNameToVerify" is filled, "ServerName" will be used as the SNI if applicable, and "ServerNameToVerify" will be used for certificate verification. Due to the mismatch of ServerName, the regular certificate verification will always fail, so the regular certificate verification is always skipped and a custom verification will be used instead. This option is only for matching similar options like [`name-cert-verify`](https://github.com/MetaCubeX/mihomo/commit/5677fd38088efc9cc3abe7ed54fefeeb1bea0ac4) or [`verifyPeerCertByName`](https://github.com/XTLS/Xray-core/commit/2c92339f95fe9aa493b6ae51d3b07017a44c4014) in other software.

### REALITY

Yet another TLS-like [protocol](https://github.com/XTLS/REALITY) that bahaves as if it performs a TLS handshake with a legit website (commonly known as "stealing the certificate"). Some target websites will treat this behavior as DoS.

* Similar ideas and actual code like this protocol had appeared (e.g. [Cloak](https://github.com/cbeuw/Cloak), circa 2019) before the appearance of this protocol (circa 2023).
* Because Xray hardcodes its version code into the protocol field and its servers can be configured to refuse providing services to clients that do not meet their version code requirements, this software hardcodes an Xray version code in the protocol field and the hardcoded Xray version code may cause some Xray servers refuse to provide services for you.
* Some versions of Xray REALITY server (26.7.11-26.7.28) by default refuse the hardcoded Xray version code sent by this software, causing this software unable to connect. They claims that the purpose is to block clients with so-called "characteristics flaw", but it is absurd to determine the presence of such a "flaw" by the version code. Furthermore, **the so-called "characteristics flaw" does not exist in the REALITY client implementation of this software** unless the user explicitly enables the "disable REALITY X25519MLKEM768" option. Modifying the hardcoded version code does not help for all history versions of this software being ​blackly blocked, and can't prevent this software from being ​blackly blocked again in the future. Therefore, as a client-side user, you should demand that Xray, the root cause of this problem, resolve the problem, rather than demanding this software compromise itself to accommodate the issue; as a server-side user, you should boycott Xray and switch to a different server implementation. The "characteristics flaw" Xray claimed is in fact third-party software being forced to workaround the incompatibility issues caused by the X25519MLKEM768 breaking change created by Xray due to REALITY design limitation. However, Xray turned around and blamed third-party software.
* Some versions of Xray REALITY server (starting from 26.9.8) refuse key share without X25519MLKEM768 and key share with X25519 before X25519MLKEM768, causing many uTLS fingerprints in software unable to connect. They claims that the purpose is to block clients with so-called "characteristics flaw", but it is absurd to restrict the pattern of TLS Client Hello. Therefore, as a client-side user, you should demand that Xray, the root cause of this problem, resolve the problem, rather than demanding this software compromise itself to accommodate the issue; as a server-side user, you should boycott Xray and switch to a different server implementation.
* This protocol relies on specific TLS key share (X25519 before，X25519 or X25519MLKEM768 currently). It [has made](https://github.com/XTLS/REALITY/commit/f07c896f719a28e829cb9071d927a73ff30341e9) and will have to continuously make breaking changes to adapt for new TLS key shares. Enable "disable REALITY X25519MLKEM768" if the target website supports X25519MLKEM768 and you are using a uTLS fingerprint that supports X25519MLKEM768 and the server does not support the breaking change of REALITY X25519MLKEM768.
* Short ID: No practical significance but is is usually used by servers to provide differentiated treatment or even refuse to provide services for various clients.
* uTLS fingerprint: Use uTLS library to imitate the TLS Client Hello of some popular browsers. uTLS helps circumvent censorship of TLS Client Hello fingerprinting, but also exposes some additional patterns because of parroting (as [*The Parrot is Dead*](https://people.cs.umass.edu/~amir/papers/parrot.pdf)). Do not use if the fingerprint of Go is not blocked, and do not rely on it as a long-term solution if you have to use it. Use [NaïveProxy-REALITY](https://github.com/XTLS/naiveproxy-reality) instead of uTLS for a relatively realistic browser imitation.
* Xray enforces this protocol to use uTLS. However, since Version 0.17.58, this software does not use REALITY implemented based on uTLS by default and uses REALITY implementation forked from Go standard library TLS by default.
* Xray explicitly disallows using REALITY with WS or HTTPUpgrade, but sing-box does not have this restriction. This software previously supported such a combination, but the support has been removed.

## Proxy chain

Order: front proxy (entry node) is at the top and landing proxy (exit node) is at the bottom. Incompatible with load balancing.

* Shadowsocks with SIP003 plugin can be the front proxy only.
* A proxy with WebSocket browser forwarding or XHTTP browser forwarding enabled can be the front proxy only.

## Load balancing

Strategy: Random, leastPing, and leastLoad. Incompatible with proxy chain.

Load balancing is not a main feature of this software; it is merely functional and may not have a good user experience. It is only from SagerNet and retained, but no effort will be devoted to support or improve it.

## Custom config

Configs exported by this software can be a reference. You may need to read the source code for this. Document contributions welcome. Custom config has no compatibility guarantee.

A complete Exclave-core configuration.

* Some parameters in a full configuration are enforced to be modified to make them work on Android.

0.17.30 and before: Refer to [SagerNet document * Custom config (V2Ray)](https://web.archive.org/web/20230309145401/https://sagernet.org/configuration/).

Since 0.17.31:

- Inbound is not required. Traffic from TUN does not go through the inbounds.

- Inbound tag "socks", "tun" and "dns-in" are reserved. Do not use them in inbounds.

- The configuration requires the presence of a DNS outbound, and DNS traffic from TUN (with tag "dns-in") must be routed to this DNS outbound.

Example configuration:

<details>

```json
{
  "dns": {
    "servers": [
      {
        "address": "localhost"
      }
    ]
  },
  "log": {
    "loglevel": "debug"
  },
  "outbounds": [
    {
      "protocol": "freedom"
    },
    {
      "protocol": "dns",
      "tag": "dns-out"
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "inboundTag": [
          "dns-in"
        ],
        "outboundTag": "dns-out",
        "type": "field"
      }
    ]
  }
}
```

</details>

### Custom outbound

A single `OutboundObject` of Exclave-core.

* Unsupported fields are ignored. Global settings in software are applied.

## Protocols that exist in this software but are not supported

These protocols do exist in this software but are not shown to the users by default, and may get changed or removed at any time (bug reports are still accepted). You need to enable them through "experimantal flags" yourself if you must use them.

<details>

### sing-uot (v2)

This is a magic address [private protocol](https://sing-box.sagernet.org/configuration/shared/udp-over-tcp/) for UDP over TCP (also known as "UoT") invented by sing-box. It is NOT part of the original protocol (i.e. Shadowsocks, Shadowsocks 2022, TUIC, SOCKS5, SOCKS4A and NaïveProxy).

UDP over stream: This is the [variant](https://sing-box.sagernet.org/zh/configuration/outbound/tuic/#udp_over_stream) on QUIC of the private UDP over TCP protocol from sing-box. It uses QUIC stream to proxy UDP.

### sing-mux

This is a magic address [private protocol](https://sing-box.sagernet.org/configuration/shared/multiplex/) for multiplexing from sing-box. It is NOT part of the original protocol (i.e. Shadowsocks, Shadowsocks 2022, Trojan, VMess and VLESS).

sing-mux operates on UDP in the form of "UDP over TCP", so it conflicts with sing-uot. If you must enable both of them, TCP will use sing-mux and UDP will use sing-uot.

* h2mux: The mutiplexing mechanism from [Go HTTP/2 library](https://golang.org/x/net/http2) is used.
* smux: [Smux](https://github.com/xtaci/smux) is used.
* yamux: [Yamux](https://github.com/hashicorp/yamux) is used.
* Padding: Pad TLS handshake to mitigate so-called "TLS in TLS" issue. You should only enable "padding" for protocols based on TLS (or REALITY). This "padding" is largely inspired by the padding mechanism from NaïveProxy.
* Brutal: The [port](https://github.com/apernet/tcp-brutal) of Hysteria's bandwidth-robbing Brutal "congestion control" on TCP. This functionality is intentionally not supported by this software.

</details>

<!--Exclave wiki by dyhkwong is marked CC0 1.0 Universal. To view a copy of this mark, visit https://creativecommons.org/publicdomain/zero/1.0/.-->
