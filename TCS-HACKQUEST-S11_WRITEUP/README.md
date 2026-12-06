# TCS HackQuest Season 11 — Round 1 Write-up

A collection of notes and investigation steps for eight challenges solved during TCS HackQuest Season 11, Round 1.

> **Spoiler notice:** This write-up contains solution approaches and flags. Check the event rules before publishing challenge solutions or flags publicly.

## Overview

| Challenge | Points | Status |
|---|---:|---|
| Identity Leak | 100 | Solved |
| Spin Your Luck | 100 | Solved |
| Click Bait | 100 | Solved |
| Murphy's Echoes | 300 | Solved |
| Secret Kickoff | 100 | Solved |
| Cipher Spice | 300 | Solved |
| Birth of an Admin | 300 | Solved |
| The Forgotten Agent | 500 | Solved |

**Round 1 result:** 8 challenges solved — 1,800 points.

---

## 1. Identity Leak — 100 Points

### Flag

```text
HQ11{519f2daf78631068602e4b31edf7a9d3}
```

### Approach

1. The challenge provided two PEM files: a certificate and a private key.
2. I inspected the certificate using OpenSSL:
   ```bash
   openssl x509 -in cert_8a51bA9CBC.pem -text -noout
   ```
3. The certificate output contained a Base64-encoded comment.
4. I decoded the comment to recover the flag.

### Evidence

![Certificate inspection](images/identity-leak/01-certificate-inspection.png)

![Flag submission](images/identity-leak/02-flag-submission.png)

---

## 2. Spin Your Luck — 100 Points

### Flag

```text
HQ11{e655c7247d9e6ff4d6b90bc5850e2120}
```

### Approach

1. I inspected the challenge's JavaScript to understand how the prize wheel selected an outcome.
2. I found that the jackpot was disabled by the `jackpotEnabled: false` setting.
3. I examined `selectSpinOutcome()` and traced how the jackpot was excluded from normal spins.
4. I changed `jackpotEnabled` to `true` and controlled `Math.random()` so the selection reached the Grand Jackpot outcome.
5. After spinning the wheel, the challenge revealed the flag.

### Evidence

![Jackpot analysis](images/spin-your-luck/01-jackpot-analysis.png)

![Flag submission](images/spin-your-luck/02-flag-submission.png)

---

## 3. Click Bait — 100 Points

### Flag

```text
HQ11{cf6429be1bd0e499130e03a65c821456}
```

### Approach

1. I examined the supplied PowerShell script and identified Base64 encoding and XOR encryption.
2. I inspected the `b7_x` function to understand how the encrypted payload was decrypted.
3. I traced the key-generation process and found Base64-encoded key components.
4. I recreated the decryption logic in Python, using the repeating XOR key, rather than executing the PowerShell script.
5. I decoded the payload and inspected the output to obtain the flag.

### Evidence

![Script analysis](images/click-bait/01-script-analysis.png)

![Payload decryption](images/click-bait/02-payload-decryption.png)

![Flag submission](images/click-bait/03-flag-submission.png)

---

## 4. Murphy's Echoes — 300 Points

### Flag

```text
HQ11{a1e4d27be472073244da9e9904591403}
```

### Approach

1. I opened the provided PCAP file in Wireshark and inspected the captured traffic.
2. I noticed unusual ICMP packets originating from `10.8.0.7`.
3. I filtered the capture to ICMP traffic and inspected the IPv4 headers.
4. I found that the IPv4 Fragment Offset values carried encoded data.
5. I arranged the packets using the IPv4 Identification field and copied the corresponding offsets in order.
6. I converted the values to ASCII using a small Python script to recover the hidden message and flag.

### Evidence

![ICMP packet analysis](images/murphys-echoes/01-icmp-packet-analysis.png)

![Fragment offset decoding](images/murphys-echoes/02-fragment-offset-decoding.png)

![Flag submission](images/murphys-echoes/03-flag-submission.png)

---

## 5. Secret Kickoff — 100 Points

### Flag

```text
HQ11{dOf5293a0fef6a7f43ddc4bf65c72643}
```

### Approach

1. The challenge provided a `.mailbox` file containing an email with a hidden secret.
2. I examined the numbers in the email and identified a pattern related to alphabet positions.
3. I multiplied each value by 26 and rounded it to the nearest integer.
4. I mapped the resulting values to letters using the `A=1` to `Z=26` mapping.
5. This produced ciphertext. I used a Python script to test Caesar cipher shifts and recover the location phrase: `DEEP INDIGO SEDIMENTARY DUNES`.
6. I submitted the recovered location in the challenge to obtain the flag.

### Evidence

![Mailbox evidence](images/secret-kickoff/01-mailbox-evidence.png)

![Numeric decoding](images/secret-kickoff/02-numeric-decoding.png)

![Cipher analysis](images/secret-kickoff/03-cipher-analysis.png)

![Recovered secret location](images/secret-kickoff/04-secret-location.png)

![Flag submission](images/secret-kickoff/05-flag-submission.png)

---

## 6. Cipher Spice — 300 Points

### Flag

```text
HQ11{7b2ad9e2d8aeada224dc56a9a786776f}
```

### Approach

1. The challenge supplied an executable that prompted for a flag, suggesting that the expected value was embedded in its program logic.
2. I used the `strings` command to inspect readable strings and locate relevant data and logic.
3. I identified the `spice_cipher`, `rotate_left`, and `TARGET_BYTES` components.
4. I reversed the transformation used by `spice_cipher`: XOR with `0xA1` followed by a 2-bit left rotation. I implemented the inverse operations in Python.
5. Running the Python script recovered the flag.

### Evidence

![Binary analysis](images/cipher-spice/01-binary-analysis.png)

![Reverse decoding](images/cipher-spice/02-reverse-decoding.png)

---

## 7. Birth of an Admin — 300 Points

### Flag

```text
HQ11{843deb2ed12f484b8da2b5caedc9817d}
```

### Approach

1. I queried `/api/docs` to review the public REST endpoints. The response headers also contained a `Link` header pointing to `/_discovery`.
2. The discovery endpoint required a CAPTCHA. After solving it, I received an `X-Discovery-Token` valid for 10 minutes.
3. I retrieved the discovery document, which revealed an undocumented JSON-RPC 2.0 endpoint at `/api/rpc`. Its authentication expected the `session_token` cookie value as a Bearer token rather than the JWT.
4. I called `system.listAllMethods` and reviewed the returned methods. Two notable methods were `admin.getUserDetails` and `debug.getSessionToken`, both marked `requiresAdmin: false`.
5. I called `admin.getUserDetails` with `userId: 1` and received an admin record containing an API key, indicating a missing ownership check (IDOR).
6. I supplied that API key to `debug.getSessionToken` and received an admin session token.
7. I used the token as the `session_token` cookie when accessing `/secrets`, which revealed the flag.

### Evidence

![API discovery and investigation](images/birth-of-an-admin/01-api-discovery.png)

![Flag submission](images/birth-of-an-admin/02-flag-submission.png)

---

## 8. The Forgotten Agent — 500 Points

### Flag

```text
HQ11{41105:AG-03:TB-2:MSK-2024-PROD-3af2a752}
```

### Approach

1. I extracted the ZIP archive, read its `README.md`, and noted the expected flag format.
2. I analyzed endpoint logs and browser history to identify the suspicious download and the first PowerShell process (`PID 41105`).
3. I inspected network logs for the suspicious external connection and access to the older AI gateway.
4. I reviewed the AI platform logs and identified `AG-03` as the agent involved in the suspicious execution.
5. I checked the threat-model documentation and identified the crossed trust boundary as `TB-2`.
6. I examined the Vault audit logs and recovered the exposed model-signing key value.
7. I correlated the four findings and assembled them in the required flag format.

### Evidence correlation

| Evidence | Finding |
|---|---|
| Initial process | `41105` |
| Agent ID | `AG-03` |
| Trust boundary | `TB-2` |
| Secret value | `MSK-2024-PROD-3af2a752` |

### Screenshots

![Endpoint log analysis](images/forgotten-agent/01-endpoint-log-analysis.png)

![Network log analysis](images/forgotten-agent/02-network-log-analysis.png)

![Agent log analysis](images/forgotten-agent/03-agent-log-analysis.png)

![Vault audit evidence](images/forgotten-agent/04-vault-audit.png)

![Evidence correlation](images/forgotten-agent/05-evidence-correlation.png)

![Flag submission](images/forgotten-agent/06-flag-submission.png)

---

## Tools and Techniques

- **OpenSSL** — certificate inspection
- **Browser Developer Tools** — JavaScript inspection and client-side logic analysis
- **Python** — decoding, XOR operations, and cipher analysis
- **Wireshark** — PCAP and ICMP packet analysis
- **Linux command-line tools** — executable string inspection
- **HTTP/API analysis** — endpoint discovery, JSON-RPC inspection, and authentication-flow analysis
- **Log analysis** — endpoint, network, AI platform, and Vault audit correlation

## Disclaimer

This repository documents my participation and technical learning from TCS HackQuest Season 11, Round 1. The material is shared for educational and CTF write-up purposes. Challenge flags and solution details are included as spoilers.
