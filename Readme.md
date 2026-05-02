# Intercepting Android Traffic with Burp Suite
## Laboratory Documentation & Audit Report

---

```
Author        Laila ELAMIRI
Date          May 02, 2026
Tool          Burp Suite Community Edition v2026.3.3
Platform      Windows 10 (Build 22621) + Android Emulator sdk_gphone16k_x86_64
Target        testphp.vulnweb.com  [authorized training target]
Proxy         10.0.2.2:8080
```

---

## 1. Learning Objectives

By the end of this lab, the following competencies are demonstrated:

| Objective | Description | Status |
|---|---|---|
| O-1 | Verify that an Android browser routes traffic through Burp Suite | Validated |
| O-2 | Identify the essential components of an HTTP request | Validated |
| O-3 | Explain the difference between HTTP and HTTPS, and the role of a CA certificate in a lab context | Validated |
| O-4 | Produce a structured audit trace with evidence and context | Validated |

---

## 2. Lab Rules & Ethics

This lab was conducted under the following non-negotiable constraints:

- Traffic was intercepted exclusively toward the authorized target (`testphp.vulnweb.com`), a dedicated security training application.
- No personal accounts, credentials, or sensitive data were involved at any point.
- The Burp CA certificate was installed only on the Android emulator, not on any physical device.
- The certificate must be removed at the end of the session (see Section 6).
- The lab network is isolated from production systems.

Any deviation from these rules would invalidate the results and constitute unauthorized interception.

---

## 3. Lab Configuration

These parameters were established before any capture began, and serve as the reproducibility baseline for this session.

| Parameter | Value | Source |
|---|---|---|
| Host IP (`<IP_HOTE>`) | `192.168.1.5` | `ipconfig` — Wi-Fi adapter |
| Proxy port (`<PORT_PROXY>`) | `8080` | Burp Suite listener |
| Emulator-to-host alias | `10.0.2.2` | Android Studio built-in |
| Burp listener scope | `*:8080` (All interfaces) | Modified from default loopback |
| Intercept state at start | OFF | Deliberate — prevents blocking during setup |

---

## 4. Step-by-Step Walkthrough

---

### Step 1 — Setting Up Burp Suite

**Procedure**

Burp Suite Community Edition v2026.3.3 was launched and a Temporary Project was created using default settings. The Proxy tab was opened and the Intercept sub-tab confirmed.

The intercept state was verified to be **OFF** before any traffic was routed through the tool. This is intentional: activating interception before validating the proxy configuration would block all traffic and produce a broken, non-reproducible environment.

**What was observed**

- The HTTP history tab was present and empty, as expected at session start.
- The intercept toggle was accessible and inactive.

**Common mistakes to avoid**

Starting with interception ON causes the emulator browser to hang indefinitely, which many beginners mistake for a network error rather than a proxy configuration issue.




---

### Step 2 — Configuring the Proxy Listener

**Procedure**

Navigated to Proxy > Proxy settings > Proxy listeners. The default listener was active on `127.0.0.1:8080`. This address is the loopback interface — it is invisible to any external process, including the Android emulator.

The listener was edited: **Bind to address** was changed from "Loopback only" to **"All interfaces"**. After saving, the listener displayed `*:8080`, confirming it now accepts connections from any network interface on the machine.

**What was observed**

- Listener status: Running
- Interface after modification: `*:8080`
- Port: `8080`

**Why this matters**

The Android emulator is not a loopback client. It communicates with the host machine over a virtualized network interface. Without "All interfaces", the emulator's requests would reach a closed door.

---

><img width="1081" height="567" alt="Screenshot 2026-05-02 185858" src="https://github.com/user-attachments/assets/1e6798a1-597e-4d05-aaf4-4657a11e00d5" />
---

### Step 3 — Identifying the Host Machine IP

**Command executed**

```
ipconfig
```

**Network interfaces found**

| Interface | IPv4 Address | Selected |
|---|---|---|
| Ethernet | Disconnected | No |
| Tailscale | `100.127.233.8` | No — active VPN |
| Wi-Fi | `192.168.1.5` | Yes |
| VMware VMnet1 | `192.168.199.1` | No — virtual adapter |
| VMware VMnet8 | `192.168.159.1` | No — virtual adapter |
| WSL (Hyper-V) | `172.22.16.1` | No — WSL bridge |

**Selected host IP: `192.168.1.5`**

Note: Android Studio emulators expose a special alias — `10.0.2.2` — which always resolves to the host machine, regardless of its actual Wi-Fi IP. This alias was used in Step 4 for greater reliability.

---

> <img width="1095" height="207" alt="image" src="https://github.com/user-attachments/assets/b594896c-d73c-4dd2-a938-6cf8ba3a8c1b" />


---

### Step 4 — Configuring the Android Emulator Proxy

**Procedure**

Inside the Android emulator:

1. Settings > Wi-Fi > AndroidWifi — long press > Modify network
2. Advanced options > Proxy: **Manual**
3. Proxy hostname: `10.0.2.2`
4. Proxy port: `8080`
5. Saved

**What was observed**

- Proxy mode displayed as "Manual"
- Hostname and port matched the lab parameters from Steps 2 and 3

**Why the proxy must be set here**

Without this configuration, the emulator browser sends traffic directly to the internet. Burp Suite never sees it. The proxy setting is the bridge that routes browser requests through the analysis tool first.

---

> <img width="245" height="500" alt="Screenshot 2026-05-02 190849" src="https://github.com/user-attachments/assets/a928a2e2-c2ce-4b79-b49a-4912b198eb65" />



---

### Step 5 — First Capture: HTTP Traffic Validation

**Procedure**

The emulator browser was opened and navigated to:

```
http://testphp.vulnweb.com
```

Burp Suite > Proxy > HTTP history was checked for incoming entries.

**What was observed**

- Multiple GET requests to `testphp.vulnweb.com` appeared in HTTP history
- Background Android system traffic (Google APIs) also appeared — this is expected behavior
- Each row displayed: method, URL, status code, response length, MIME type, timestamp

This confirmed that the full capture chain was operational: emulator > proxy > Burp > target.

---

> <img width="1919" height="377" alt="Screenshot 2026-05-02 191029" src="https://github.com/user-attachments/assets/08350498-ab8f-4c93-8c83-ae51c9fb6d3e" />


---

### Step 6 — Reading a Request as an Analyst

**Request selected:** `GET /time/1/current` toward `clients2.google.com`

This request was analyzed using both the Raw view and the Inspector panel in Burp Suite.

---

**Request line**

```
GET /time/1/current?cup2key=9:uLYHnz...&cup2hreq=e3b0c442... HTTP/1.1
```

| Component | Value | Meaning |
|---|---|---|
| Method | `GET` | Read operation, no request body |
| Path | `/time/1/current` | Resource being requested |
| Protocol | `HTTP/1.1` | Protocol version |

---

**Query parameters (2)**

| Name | Value | Security note |
|---|---|---|
| `cup2key` | `9:uLYHnzOlBORhr9PM1...` | Token exposed in plain text in the URL |
| `cup2hreq` | `e3b0c44298fc1c149afbf4...` | Hash/token exposed in plain text in the URL |

Both parameters are transmitted as part of the URL. This means they appear in server access logs, browser history, and any HTTP Referer headers — all locations where an attacker with partial access could extract them.

---

**Request headers (6)**

| Header | Value | Purpose |
|---|---|---|
| `Host` | `clients2.google.com` | Target server identifier |
| `User-Agent` | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36` | Reveals OS, browser, and platform |
| `Pragma` | `no-cache` | Bypass cached responses |
| `Cache-Control` | `no-cache` | Same intent as Pragma |
| `Accept-Encoding` | `gzip, deflate, br` | Accepted compression formats |
| `Connection` | `keep-alive` | Persistent connection |

---

**Cookies**

None present in this request.

---

> <img width="1426" height="525" alt="Screenshot 2026-05-02 191120" src="https://github.com/user-attachments/assets/c050c83e-acf0-4bea-b035-3a009d1cbd5f" />


---

### Step 7 — Controlled Interception

**Procedure**

1. Burp > Proxy > Intercept > clicked "Intercept is off" — toggled to ON
2. Emulator browser refreshed `http://testphp.vulnweb.com`
3. The request appeared in the Intercept tab, frozen in transit
4. "Forward" was clicked once to release it
5. Intercept was immediately toggled back to OFF

**What was observed**

- The request `GET http://testphp.vulnweb.com/` was held in the intercept queue
- The emulator browser displayed a loading state — the page could not load while the request was blocked
- Releasing with "Forward" allowed normal page load to resume

**Passive vs. active mode**

This step illustrates the core distinction between two analyst postures:

- **Passive (HTTP history):** requests pass through transparently; the analyst reads the log after the fact
- **Active (Intercept):** the proxy holds each request until the analyst decides to forward, drop, or modify it

In a training context, passive observation is the appropriate default. Interception is a targeted tool, not a permanent state.

---

> <img width="943" height="412" alt="Screenshot 2026-05-02 191607" src="https://github.com/user-attachments/assets/fc7fd33e-1d0f-4ffe-9b95-fac86d235074" />


---

### Step 8 — HTTPS and the CA Certificate

#### 8a. The error without a CA certificate

The emulator browser navigated to:

```
https://testphp.vulnweb.com
```

**Result:** `NET::ERR_CERT_AUTHORITY_INVALID`

Chrome displayed: *"Your connection is not private"*

**Why this happens**

When an HTTPS request passes through Burp, the proxy terminates the TLS connection and presents its own certificate to the browser. Android does not recognize Burp's certificate authority — it was not issued by a trusted root CA. The browser correctly refuses the connection.

```
Emulator  -->  Burp (presents its own certificate)  -->  testphp.vulnweb.com
                      |
                      Burp's CA is unknown to Android
                      --> certificate error, connection refused
```

---

><img width="244" height="487" alt="Screenshot 2026-05-02 191659" src="https://github.com/user-attachments/assets/1bc7a003-c67b-4dd0-b13b-607cf85129bf" />


---

#### 8b. Installing the Burp CA certificate

**Export from Burp (on the host machine)**

Proxy settings > Import/export CA certificate > Export > Certificate in DER format

Saved to: `C:\Users\hp\Documents\burp.der`

**Transfer to the emulator via ADB**

```
adb push C:\Users\hp\Documents\burp.der /sdcard/burp.der
```

Result:
```
C:\Users\hp\Documents\burp.der: 986 bytes in 0.003s
```

**Installation on the emulator**

Settings > Security > Encryption & credentials > Install a certificate > CA certificate > selected `burp.der`

Confirmation message: *"CA certificate installed"*

---

> <img width="319" height="638" alt="Screenshot 2026-05-02 192441" src="https://github.com/user-attachments/assets/af9e8108-dec9-4988-8980-ccda6054e2f5" />


---

#### 8c. HTTPS capture after installation

Navigation to `https://testphp.vulnweb.com` completed without error. HTTP history showed:

```
https://testphp.vulnweb.com   GET   /   [TLS: checked]
```

**The trust chain with CA installed:**

```
Emulator  -->  Burp (certificate signed by its own CA)  -->  testphp.vulnweb.com
                      |
                      Android now trusts Burp's CA
                      --> TLS handshake accepted, traffic readable in Burp
```

---

> <img width="940" height="46" alt="Screenshot 2026-05-02 192905" src="https://github.com/user-attachments/assets/748f036f-df0e-4538-b109-b223865d7e49" />

---

## 5. Audit Report

---

### Scope and Context

```
Tester          Laila ELAMIRI
Date            May 02, 2026
Tool            Burp Suite Community Edition v2026.3.3
Environment     Android Emulator (sdk_gphone16k_x86_64) on Windows 10
Target          testphp.vulnweb.com — authorized security training application
Host IP         192.168.1.5
Proxy port      8080
```

This report documents observations made during a passive traffic analysis session. No requests were modified. No active attacks were performed. The scope is strictly limited to reading and interpreting traffic between the emulator browser and the authorized target.

---

### Findings

---

#### Finding F-1 — Sensitive tokens transmitted in plain URL parameters

**What was observed**

Two parameters — `cup2key` and `cup2hreq` — were transmitted as part of the query string over HTTP:

```
GET /time/1/current?cup2key=9:uLYHnz...&cup2hreq=e3b0c442... HTTP/1.1
```

**Why it matters**

Query string parameters are not private. They are recorded in server access logs, browser history, browser autocomplete databases, and forwarded in Referer headers to third-party resources. A token or session identifier in a URL is effectively a token in a log file.

**Risk level:** Medium

**Recommendation**

Sensitive identifiers and tokens should be transmitted in HTTP headers (e.g., `Authorization`, or a custom `X-` header), not in the URL. This prevents accidental exposure in logs and referrer chains.

---

#### Finding F-2 — Application accessible over unencrypted HTTP

**What was observed**

The target served content over HTTP (port 80) with no redirect to HTTPS. All request and response data — including headers, parameters, and page content — transited in clear text.

**Why it matters**

An attacker positioned on the same network segment can read the full contents of every request and response without any active attack. This lab itself demonstrated this capability using nothing more than a standard proxy tool running on the host machine.

**Risk level:** High

**Recommendation**

Enforce HTTPS for all resources. Implement HTTP Strict Transport Security (HSTS) to prevent browsers from connecting over plain HTTP. Redirect all port 80 traffic to port 443.

---

#### Finding F-3 — Full client platform disclosed via User-Agent

**What was observed**

The `User-Agent` header revealed:

```
Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Mobile Safari/537.36
```

This discloses the operating system (Android 10), browser engine (Blink/Chrome 145), and device class (mobile).

**Why it matters**

This information enables attacker fingerprinting and platform-specific targeting. While the client cannot fully suppress the User-Agent, server-side logic should never rely on it for security decisions.

**Risk level:** Low / Informational

**Recommendation**

Applications should be tested under the assumption that clients will send arbitrary or spoofed User-Agent strings. Do not use User-Agent as an authentication or authorization signal.

---

#### Finding F-4 — Session cookie attributes not verified

**What was observed**

None of the captured requests toward `testphp.vulnweb.com` carried session cookies during this session window.

**Note**

This finding is informational. Session cookie behavior should be re-evaluated during an authenticated test session. The absence of cookies here does not imply the application has no session management.

**Recommendation**

When session cookies are present, verify the following attributes: `Secure` (prevents transmission over HTTP), `HttpOnly` (prevents JavaScript access), and `SameSite=Strict` or `Lax` (prevents cross-site request forgery vectors).

---

### Summary Table

| ID | Finding | Risk | Recommendation |
|---|---|---|---|
| F-1 | Tokens in URL query string | Medium | Move sensitive values to Authorization headers |
| F-2 | Application served over HTTP | High | Enforce HTTPS and HSTS |
| F-3 | Full platform info in User-Agent | Low | Do not rely on UA for security logic |
| F-4 | Session cookie attributes not verified | Informational | Re-test during authenticated session |

---

### Observations, Assumptions, and Recommendations

Good audit practice requires keeping three categories distinct:

**Observed — factual, evidence-backed**
- Tokens appear in plain text in URL parameters over HTTP
- The application responds on port 80 without TLS
- The User-Agent header exposes OS and browser version

**Assumed — reasonable inference, not directly verified**
- The tokens `cup2key` and `cup2hreq` carry session or authentication value — inferred from naming and transmission pattern, not confirmed through further testing
- The application likely has authenticated endpoints not covered in this session

**Recommended — defensive posture, applicable regardless of confirmed exploitability**
- HTTPS enforcement, secure cookie attributes, and token placement in headers are best practices that hold true whether or not exploitation was demonstrated

---

## 6. Lab Cleanup

The following steps must be completed before ending the session:

- [ ] Remove proxy from the emulator: Settings > Wi-Fi > AndroidWifi > Proxy > None
- [ ] Delete the Burp CA certificate: Settings > Security > Trusted credentials > User tab > remove PortSwigger
- [ ] Close Burp Suite without saving (Temporary Project — no disk persistence)
- [ ] Revert Burp listener to loopback only, or close the application entirely
- [ ] Confirm no proxy configuration remains active on any physical device

A lab that is not cleaned up becomes a liability. Any residual proxy configuration or installed CA certificate on a device that leaves the controlled environment represents a real and unnecessary attack surface.

---

*This document was produced as part of a mobile security training lab. The target was an authorized, purpose-built vulnerable application. No unauthorized systems were accessed or affected.*

*Author: Laila ELAMIRI — Burp Suite Community Edition v2026.3.3 — May 02, 2026*
