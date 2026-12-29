# Lab 28 - Technical Analysis Report

## 1. Capture Information

| Property | Value |
|---|---|
| Capture date | 18 December 2026 |
| Interface | Wi-Fi 2 |
| Duration | 60 seconds |
| Capture filter | tcp port 443 |
| Packets | 2,651 |
| File size | 2,213,644 bytes |
| Format | PCAPNG |

## 2. TLS Handshake Analysis

TShark identified 27 Client Hello packets and 27 Server Hello packets.

All 27 observed Server Hello messages contained supported version 0x0304, identifying TLS 1.3.

The legacy version field was 0x0303. This is expected for TLS 1.3 compatibility and must not be interpreted as proof of TLS 1.2 negotiation.

## 3. Cipher Suite Analysis

| Cipher Suite | Hexadecimal | Count |
|---|---|---:|
| TLS_AES_128_GCM_SHA256 | 0x1301 | 18 |
| TLS_AES_256_GCM_SHA384 | 0x1302 | 9 |
| Total | | 27 |

Both observed cipher suites are defined for TLS 1.3.

## 4. Encrypted Application Data

The display filter tls.record.content_type == 23 identified 232 packets containing TLS application-data records.

These records indicate encrypted TLS application traffic. Their contents were not decrypted.

## 5. SNI Analysis

Thirteen unique hostnames were extracted from Client Hello messages:

1. content-autofill.googleapis.com
2. dit.whatsapp.net
3. en.wikipedia.org
4. login.live.com
5. mobile.events.data.microsoft.com
6. ogads-pa.clients6.google.com
7. self.events.data.microsoft.com
8. teams.live.com
9. thumb.wikimedia.org
10. tunnel.googlezip.net
11. upload.wikimedia.org
12. www.googleadservices.com
13. www.googletagmanager.com

SNI can expose requested hostnames during conventional TLS handshakes. The presence of a hostname does not establish what application data was exchanged.

## 6. Protocol Hierarchy

TShark reported:

- Ethernet: 2,651 frames
- IPv4: 522 frames across the hierarchy
- IPv6: 2,129 frames across the hierarchy
- VLAN: 795 frames

The hierarchy contains nested protocol layers. These figures should not be added together as independent packets.

## 7. Security Observations

- TLS 1.3 was successfully negotiated in all 27 observed Server Hello packets.
- AES-GCM cipher suites were observed.
- Encrypted application-data records were present.
- SNI exposed destination hostnames.
- IPv4, IPv6, and VLAN-tagged traffic appeared in the capture.

## 8. Limitations

- The capture represents a single 60-second observation.
- Background browser and system traffic was included.
- No TLS payload decryption was performed.
- Certificate trust, hostname validation, and complete TLS configuration were not independently assessed.
- Packet counts do not necessarily represent unique connections or sessions.

## 9. Conclusion

The practical exercise successfully demonstrated TLS 1.3 handshake analysis, negotiated cipher-suite identification, SNI extraction, encrypted application-data identification, and protocol hierarchy analysis using Wireshark and TShark.

The results are based on observed packet evidence and do not constitute a comprehensive security audit.

## 7. Advanced TLS Client Capability Analysis

Additional inspection was performed on 29 December 2026 using TShark 4.6.10.

### 7.1 ALPN Offers

24 Client Hello packets contained ALPN offers:
- h2 (HTTP/2)
- http/1.1 (HTTP/1.1)

The server-selected ALPN protocol was not visible. In TLS 1.3, ALPN selection is carried in the encrypted EncryptedExtensions message.

### 7.2 Supported Groups

27 Client Hello packets were inspected. Advertised groups included:
- X25519
- secp256r1
- secp384r1
- X25519MLKEM768 (0x11ec), a hybrid post-quantum key-exchange group.

GREASE values were also observed. These are intentional compatibility-testing values.

The presence of X25519MLKEM768 in Client Hello messages does not confirm that the server selected or negotiated it.

### 7.3 Signature Algorithms

Advertised signature schemes included:
- ECDSA with SHA-256 and SHA-384
- RSA-PSS with RSAE keys and SHA-256, SHA-384 and SHA-512
- RSA PKCS#1 with SHA-256, SHA-384 and SHA-512
- ML-DSA-44 (0x0904)
- ML-DSA-65 (0x0905)
- ML-DSA-87 (0x0906)

These values represent client-advertised capabilities, not proof that every scheme was used in an established session.

### 7.4 Limitations

- TLS session decryption was not performed.
- Server-selected ALPN could not be confirmed.
- Negotiated key-exchange groups were not independently confirmed.
- Advertised signature algorithms do not establish actual signature usage.
- This analysis is a limited passive traffic observation, not a complete TLS security audit.

Additional evidence: `evidence/advanced-tls-analysis-2026-12-29.txt`

