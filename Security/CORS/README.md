# CORS (Cross-Origin Resource Sharing) & Same-Origin Policy (SOP)

> **Quick Summary:** The **Same-Origin Policy (SOP)** isolates browser origins by blocking cross-origin reads while allowing writes and embedding. **CORS** is the HTTP header mechanism servers use to selectively relax SOP's read restriction for trusted origins.

## Table of Contents

- [The Problem: Same-Origin Policy (SOP)](#the-problem-same-origin-policy-sop)
- [How CORS, CSRF, and XSS All Lean on SOP](#how-cors-csrf-and-xss-all-lean-on-sop)
- [What Defines an Origin? (and Edge Cases)](#what-defines-an-origin-and-edge-cases)
- [Same-Origin vs. Same-Site vs. Cross-Origin](#same-origin-vs-same-site-vs-cross-origin)
- [How CORS Works (Simple vs. Preflight)](#how-cors-works)
- [CORS Request & Response Headers](#cors-response-headers)
- [Express.js Example](#expressjs-example)
- [Critical Edge Cases & Production Pitfalls](#critical-edge-cases--production-pitfalls)
- [Interview Grill: CORS & Preflight](#interview-grill-cors--preflight)
- [Harness "Grill" Questions](#harness-grill-questions)
- [Summary Cheat Matrix](#summary-cheat-matrix)

---

## The Problem: Same-Origin Policy (SOP)

By default, browsers enforce the **Same-Origin Policy (SOP)**, which isolates origins so a script on `https://domain-a.com` cannot read data from `https://domain-b.com`. This prevents malicious sites from reading your session data or private responses from other sites you are logged into.

### What SOP Actually Blocks vs. Allows (Send, Embed, Read)

SOP does **not** block all cross-origin traffic. Use the **Send, Embed, Read** mental model:

| Operation Category                 | Default SOP Behavior | Examples                                                                                                                               | Security Implication                                                                                                                         |
| :--------------------------------- | :------------------- | :------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Send (Cross-Origin Writes)**     | ✅ **Allowed**       | Links, HTTP redirects, and HTML `<form>` submissions (`GET` / `POST`).                                                                 | Because writes are allowed without CORS, servers need **CSRF tokens** and `SameSite` cookies.                                                |
| **Embed (Cross-Origin Resources)** | ✅ **Allowed**       | `<img>`, `<script src>`, `<link rel="stylesheet">`, `<video>`, and `<iframe>`.                                                         | Embedded resources can **render or execute**, but JS cannot read their raw bytes. Restrict with `CSP`, `X-Frame-Options`, `CORP`, or `COEP`. |
| **Read (Cross-Origin Data)**       | ❌ **Blocked**       | Reading `fetch()` / `XHR` response bodies, `iframe.contentWindow.document`, `localStorage`, `IndexedDB`, or tainted `<canvas>` pixels. | CORS (`Access-Control-Allow-Origin`) is required to opt in and allow JS to read the response.                                                |

> [!TIP]
> **The One-Question Rule:** When unsure about any cross-origin case, ask: **"Can the page read the bytes?"** If yes, SOP blocks it.

#### Request Sent, Read Blocked (Why CSRF Exists)

```mermaid
sequenceDiagram
    participant E as evil.test page
    participant B as Browser
    participant Bank as bank.com

    E->>B: 1. fetch("https://bank.com/api/balance", { credentials: "include" })
    B->>Bank: 2. GET /api/balance + Alice's Cookie
    Bank-->>B: 3. 200 OK + Balance ($10,000)
    Note over B: 4. Compare origins: evil.test != bank.com (No Read)
    B-->>E: 5. Error, no data (Response hidden)
```

> [!IMPORTANT]
> **The request reached `bank.com` with the cookie.**
> SOP stopped `evil.test` from reading the response—not from sending the request.
> That is why **CSRF** works: a state-changing `POST` lands and executes without needing to read any response.

### How CORS, CSRF, and XSS All Lean on SOP

```mermaid
flowchart LR
    SOP["Same-Origin Policy (SOP)<br/>Blocks Cross-Origin Reads<br/>Allows Cross-Origin Writes & Embedding"]
    SOP -->|"Relaxes Read Block (Opt-In)"| CORS["CORS<br/>Server returns Access-Control-Allow-Origin<br/>so trusted origins can read responses"]
    SOP -->|"Exploits Allowed Writes"| CSRF["CSRF<br/>Attacker triggers state-changing request<br/>(form/redirect) with user cookies; no read needed"]
    SOP -->|"Bypasses Origin Boundary"| XSS["XSS<br/>Injected script runs inside target origin,<br/>gaining full same-origin read & write access"]
```

- **CORS** is a controlled _opt-in_ that relaxes SOP's **read** restriction for trusted origins.
- **CSRF** abuses the fact that SOP _allows_ cross-origin **writes** with ambient credentials (cookies) attached, even though the attacker cannot read the response.
- **XSS** defeats SOP entirely by executing attacker JavaScript _inside_ the victim origin, turning a cross-origin attacker into a same-origin script.

## What Defines an Origin? (and Edge Cases)

An **Origin** is the exact 3-tuple of **`(scheme, host, port)`**. All three must match for two URLs to be **Same-Origin**. **Path, query (`?a=1`), and fragment (`#section`) never count** toward the origin.

| Origin (Source)         | Target (Resource)                   | Same-Origin?       | Reason / Edge Case                                                             |
| :---------------------- | :---------------------------------- | :----------------- | :----------------------------------------------------------------------------- |
| `https://my-app.com`    | `https://my-app.com/api/me?v=2#top` | ✅ **Yes**         | Path, query, and `#` fragment do not affect origin.                            |
| `https://my-app.com`    | `https://my-app.com:443/api`        | ✅ **Yes**         | Implicit default port (`443` for HTTPS, `80` for HTTP) matches.                |
| `http://localhost:4000` | `http://localhost:4001`             | ❌ **No**          | Different port.                                                                |
| `http://127.0.0.1:4000` | `http://localhost:4000`             | ❌ **No**          | Different host (`127.0.0.1` vs `localhost`).                                   |
| `http://example.com`    | `https://example.com`               | ❌ **No**          | Different scheme (`http` vs `https`).                                          |
| `https://example.com`   | `https://api.example.com`           | ❌ **No**          | Different host/subdomain.                                                      |
| `<iframe sandbox>`      | Any URL                             | ❌ **No (`null`)** | Sandboxed frames without `allow-same-origin` have an **opaque `null` origin**. |

> [!NOTE]
> **Cookie Port Gotcha (Interview Favorite):** Cookies predate SOP and ignore the port.
> They are scoped by **domain and path** (plus `Secure` for HTTPS).
> Two apps on `http://localhost:3000` and `http://localhost:4000` **share cookies**, even though they are cross-origin under SOP.

> [!WARNING]
> **Never whitelist `Access-Control-Allow-Origin: null`.** Sandboxed iframes, `file://` pages, `data:` URLs, and cross-origin redirects all send `Origin: null`. Allowing `null` lets any attacker create a sandboxed iframe to read your API.

### Same-Origin vs. Same-Site vs. Cross-Origin

Do not confuse **Same-Origin** (SOP / CORS boundary) with **Same-Site** (Cookie `SameSite` boundary, based on registrable domain eTLD+1):

| Pair                                                  | Same-Origin? | Same-Site? | Implications                                                                                            |
| :---------------------------------------------------- | :----------- | :--------- | :------------------------------------------------------------------------------------------------------ |
| `https://app.example.com` → `https://api.example.com` | ❌ **No**    | ✅ **Yes** | `SameSite=Lax`/`Strict` cookies **are sent**, but JS still needs **CORS** headers to read the response. |
| `http://example.com` → `https://example.com`          | ❌ **No**    | ❌ **No**  | Scheme mismatch makes it **Cross-Site** (Schemeful Same-Site) and **Cross-Origin**.                     |
| `https://a.github.io` → `https://b.github.io`         | ❌ **No**    | ❌ **No**  | `github.io` is on the Public Suffix List (PSL), so subdomains are distinct sites.                       |

---

## How CORS Works

CORS allows servers to "opt-in" to sharing resources with specific origins.

### 1. Simple Requests

For certain "simple" requests (e.g., GET/POST with standard headers), the browser sends the request and checks the response for the `Access-Control-Allow-Origin` header.

### 2. Preflight Requests (OPTIONS)

A **Preflight Request** is an additional safety check sent by the browser _before_ the actual request to verify that the server understands and permits the cross-origin call. It uses the **OPTIONS** HTTP method.

#### When does it happen?

The browser automatically triggers a preflight request if the call is **not a "Simple Request"** (Fetch spec: CORS-safelisted). A request triggers a preflight if **any** of these are true:

- **Method:** Uses anything other than `GET`, `HEAD`, or `POST` (e.g., `PUT`, `PATCH`, `DELETE`).
- **Content-Type:** Uses `POST` with a `Content-Type` other than `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` (e.g., `application/json` triggers a preflight).
- **Headers:** Includes any header outside the **CORS-safelisted request headers** (`Accept`, `Accept-Language`, `Content-Language`, `Content-Type`, or a single-byte `Range`). Custom headers like `Authorization`, `X-API-Key`, or `Idempotency-Key` always trigger a preflight.
- **Upload Streams:** Uses a `ReadableStream` body or attaches `XMLHttpRequest.upload` event listeners.

#### Simple vs. Preflight Request Flow (The Diagram)

```mermaid
sequenceDiagram
    participant JS as Page JS (app.com)
    participant B as Browser
    participant S as API Server (api.com)

    rect rgb(235, 245, 255)
    Note over JS,S: Path A: Simple Request (GET / POST text/plain)
    JS->>B: fetch("https://api.com/data")
    B->>S: GET /data (Origin: https://app.com)
    S-->>B: 200 OK (Access-Control-Allow-Origin: https://app.com, Vary: Origin)
    alt Origin matches
        B->>JS: Response readable
    else Missing or mismatched ACAO
        B->>JS: TypeError: Failed to fetch (Response discarded)
    end
    end

    rect rgb(255, 245, 235)
    Note over JS,S: Path B: Preflighted Request (POST JSON / Authorization header)
    JS->>B: fetch("https://api.com/order", { method: "POST", headers: { Authorization: "..." } })
    B->>S: [1] OPTIONS /order (Origin, Access-Control-Request-Method, Access-Control-Request-Headers)
    S-->>B: [2] 204 No Content (Allow-Origin, Allow-Methods, Allow-Headers, Max-Age)
    alt Preflight 2xx & Headers Match
        B->>S: [3] POST /order (Actual Request)
        S-->>B: [4] 200 OK (Access-Control-Allow-Origin)
        B->>JS: Response readable
    else Preflight non-2xx, Redirect (3xx), or Header Mismatch
        B->>JS: CORS Error (Actual request never sent)
    end
    end
```

## CORS Response Headers

The following headers are sent by the server to control how the browser handles the cross-origin request.

| Header                                 | Description                                                                                       | When to Use                                                                                        |
| :------------------------------------- | :------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------- |
| **`Access-Control-Allow-Origin`**      | Specifies which origin(s) are permitted to access the resource.                                   | **Every CORS request.** Use `*` for public APIs or specific domains for private ones.              |
| **`Access-Control-Allow-Methods`**     | Lists the HTTP methods (GET, POST, etc.) allowed for the resource.                                | **Preflight (OPTIONS).** Tells the browser which actions are valid.                                |
| **`Access-Control-Allow-Headers`**     | Lists the custom headers the client is allowed to send.                                           | **Preflight (OPTIONS).** Necessary if you use headers like `Authorization` or `X-API-Key`.         |
| **`Access-Control-Allow-Credentials`** | Indicates whether the response can be shared when the `credentials` flag is true (e.g., cookies). | **Auth scenarios.** Required if the client needs to send/receive cookies or HTTP Auth.             |
| **`Access-Control-Expose-Headers`**    | Whitelists headers that browsers are allowed to access from the response.                         | **Custom Response Headers.** Use this if your JS needs to read a custom header sent by the server. |
| **`Access-Control-Max-Age`**           | Specifies how long the results of a preflight request can be cached.                              | **Optimization.** Reduces the number of OPTIONS requests.                                          |

### `Access-Control-Allow-Origin` & `Access-Control-Allow-Credentials`: All Methods, Use Cases, Pros & Cons

| Pattern / Method                               | Headers Returned                                                                                       | When to Use / Use Case                                                                                | Pros                                                                                               | Cons / Risks                                                                                                                                      |
| :--------------------------------------------- | :----------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Wildcard (`*`) without Credentials**      | `Access-Control-Allow-Origin: *` _(omit `Allow-Credentials`)_                                          | Public APIs, open data, public CDN fonts/assets, unauthenticated `GET` endpoints.                     | Zero origin-matching logic; CDN-cacheable without `Vary: Origin`.                                  | **Cannot** be combined with `Access-Control-Allow-Credentials: true`; unsafe on internal/VPN-only APIs.                                           |
| **2. Single Static Origin + Credentials**      | `Access-Control-Allow-Origin: https://app.example.com`<br>`Access-Control-Allow-Credentials: true`     | Dedicated frontend (`app.example.com`) calling an authenticated API (`api.example.com`) with cookies. | Strongest CORS boundary; supports cookies and `Set-Cookie`; no reflection bugs.                    | Supports **only one** exact origin (cannot list multiple comma-separated origins).                                                                |
| **3. Dynamic Allowlist + `Vary: Origin`**      | `Access-Control-Allow-Origin: <matched>`<br>`Access-Control-Allow-Credentials: true`<br>`Vary: Origin` | Multi-tenant apps, multiple frontends (`app.com`, `admin.com`), or staging/preview URLs.              | Supports multiple trusted origins safely while allowing credentials.                               | Must validate against an **exact** allowlist (avoid loose regex like `endsWith`); **must** include `Vary: Origin` to prevent CDN cache poisoning. |
| **4. Blind Reflected Origin _(Anti-Pattern)_** | `Access-Control-Allow-Origin: <req.Origin>`<br>`Access-Control-Allow-Credentials: true`                | **Never in production.** Often mistakenly added to bypass CORS errors quickly.                        | None in production.                                                                                | **Critical vulnerability:** disables SOP for authenticated endpoints, letting any `evil.test` site read user data.                                |
| **5. Same-Origin Reverse Proxy**               | _(No CORS headers needed)_                                                                             | Serving frontend and `/api` under one origin (`https://app.example.com/api`) via Nginx/Cloudflare.    | Eliminates CORS completely; eliminates `OPTIONS` preflights; `SameSite=Lax` cookies work directly. | Adds proxy hop; does not apply when external third-party origins call your API.                                                                   |

#### `Access-Control-Allow-Credentials` & `fetch()` Modes

- **Only `true` is valid:** `Access-Control-Allow-Credentials` only accepts the exact string `true`. To disallow credentials, **omit the header** (do not send `false`).
- **`fetch()` `credentials` modes:**
  - `same-origin` _(default)_: Sends cookies only for same-origin requests; **never** sends cookies cross-origin.
  - `include`: Sends cookies, HTTP Basic Auth, and TLS client certs cross-origin—requires `Access-Control-Allow-Credentials: true` and an explicit origin (never `*`). Without it, the browser discards the response and ignores any `Set-Cookie` header.
  - `omit`: Never sends or stores cookies, even for same-origin requests.
- **`Authorization: Bearer` nuance:** Browser-managed ambient credentials (cookies, HTTP Auth, client certs) require `Access-Control-Allow-Credentials: true`. An explicit `Authorization: Bearer <jwt>` header set by JavaScript does **not** require `Allow-Credentials: true` (though it **does** trigger a preflight and must be listed in `Access-Control-Allow-Headers`).

---

## Express.js Example

Using the popular `cors` middleware:

```javascript
const express = require('express');
const cors = require('cors');
const app = express();

// 1. Allow ALL origins (Not recommended for production)
// app.use(cors());

// 2. Allow specific origins (Best Practice)
const allowedOrigins = ['https://trusted-app.com', 'https://another-partner.com'];

const corsOptions = {
  origin: function (origin, callback) {
    // allow requests with no origin (like mobile apps or curl requests)
    if (!origin) return callback(null, true);

    if (allowedOrigins.indexOf(origin) !== -1) {
      callback(null, true); // Origin matches whitelist
    } else {
      callback(new Error('Not allowed by CORS')); // Block the request
    }
  },
  methods: ['GET', 'POST', 'PUT'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  optionsSuccessStatus: 200,
};

app.use(cors(corsOptions));

app.get('/api/data', (req, res) => {
  res.json({ message: 'This data is cross-origin accessible!' });
});

app.listen(3000);
```

---

## Critical Edge Cases & Production Pitfalls

- **`Vary: Origin` Cache Poisoning:** If your server or CDN caches responses and dynamically sets `Access-Control-Allow-Origin` based on the request's `Origin`, you **must** return `Vary: Origin`. Without it, the CDN may cache `https://site-a.com`'s header and serve it to `https://site-b.com`, causing intermittent CORS failures.
- **Wildcard `*` with Credentials:** You cannot return `Access-Control-Allow-Origin: *` when `Access-Control-Allow-Credentials: true` (or when `fetch(..., { credentials: 'include' })` is used). Specify the exact origin.
- **Error Responses (`4xx` / `5xx`) Missing CORS Headers:** If an auth middleware or gateway returns `401`, `429`, or `500` before CORS middleware runs, the browser hides the status behind a generic CORS error. Apply CORS headers globally, including on errors.
- **Preflight Redirects Fail:** The Fetch specification forbids HTTP redirects (`301`/`302`/`307`) on `OPTIONS` preflight requests. Ensure `OPTIONS` routes (e.g., trailing-slash or HTTP-to-HTTPS redirects) return `200`/`204` directly.
- **`Access-Control-Max-Age` Browser Caps:** Browsers clamp preflight cache TTLs regardless of the server's value: Chromium caps at **2 hours (`7200`s)**, while Firefox and Safari cap at **24 hours (`86400`s)**. Setting `-1` disables caching.
- **`fetch()` Credentials Default:** `fetch()` defaults to `credentials: 'same-origin'` (cookies are **not** sent cross-origin unless `credentials: 'include'` is passed). By contrast, `<img>`, `<script>`, and `<form>` send cookies by default, gated by `SameSite`.
- **`mode: 'no-cors'` Opaque Responses:** Calling `fetch(url, { mode: 'no-cors' })` suppresses the CORS error for simple requests, but returns an **opaque response** (`status: 0`, unreadable body and headers). Use it only for fire-and-forget beacons or Service Worker asset caching.
- **`document.domain` Is Deprecated:** Legacy apps set `document.domain` to relax SOP across subdomains (`app.example.com` → `example.com`). Modern browsers disable this by default (`Origin-Agent-Cluster`); use `window.postMessage` with explicit target origins instead.
- **Case Sensitivity:** HTTP header _names_ are case-insensitive, but `Origin` values (scheme + host + port) are **case-sensitive** and must match exactly (no trailing slash).

---

## Interview Grill: CORS & Preflight

**Q: Does every cross-origin request trigger a preflight?**
**A:** No. Only "non-simple" requests trigger a preflight. Simple GET/POST requests with standard content types bypass this to save a network round-trip.

**Q: Why do we even need Preflight? Why not just send the request and check headers?**
**A:** Preflight protects **legacy servers** that weren't designed with CORS in mind. A legacy server might perform a destructive action (like `DELETE`) before it even looks at the response headers. Preflight ensures the server "opts-in" to the cross-origin call before any real data is sent.

**Q: How can we optimize or "skip" the preflight for performance?**
**A:**

1.  **Cache the Preflight:** Use the `Access-Control-Max-Age` header in the preflight response. The browser will remember the permission for X seconds and skip the OPTIONS call for subsequent requests.
2.  **Use Simple Requests:** If possible, stick to `GET` or `POST` with `text/plain` and avoid custom headers (not always practical for modern APIs).

**Q: Can I use `Access-Control-Allow-Origin: *` when `Access-Control-Allow-Credentials` is set to `true`?**
**A:** No. Browsers will block the request if both are present. When using credentials (cookies/auth), the server **must** specify a single, specific origin in the `Access-Control-Allow-Origin` header.

**Q: What happens if the Preflight (OPTIONS) returns a 404?**
**A:** The browser will treat it as a CORS failure and will **not** proceed to make the actual request. The developer will see a "CORS error" in the console.

---

## Harness "Grill" Questions

### Q1: How does CORS affect the "Double Round-Trip" problem and Web Performance?

> **Answer:** For every non-simple request (like a JSON POST), the browser must send an `OPTIONS` request first.
>
> - **The Impact:** This doubling of round-trips can significantly increase **TTFB** and **LCP**, especially on high-latency mobile networks.
> - **The "Staff" Solution:** Use the **`Access-Control-Max-Age`** header to cache the preflight for up to 24 hours. Alternatively, use an **API Gateway** to handle CORS at the Edge or move the API and Frontend to the same origin using a **Reverse Proxy** to eliminate CORS entirely.

### Q2: Explain the "Reflected Origin" vulnerability.

> **Answer:** Since `Access-Control-Allow-Origin: *` doesn't work with credentials, many developers write code that reads the incoming `Origin` header and simply echoes it back in the response.
>
> - **The Risk:** This effectively disables CORS protection. An attacker can host a malicious site, and your server will "reflect" their origin, allowing them to make authenticated requests on behalf of your users.
> - **The Correct Way:** Always validate the `Origin` against a strict **Whitelist** of trusted domains.

### Q3: What is "Private Network Access" (PNA) and why was it introduced?

> **Answer:** PNA is a security layer that prevents public websites from making requests to your internal network (e.g., your router at `192.168.1.1` or your local development server at `localhost`).
>
> - **The Attack:** An attacker could host a website that, when visited, tries to "guess" the IP of your smart home devices or local databases to exfiltrate data.
> - **The Defense:** Browsers now require an explicit `Access-Control-Allow-Private-Network: true` header and a preflight check for any request moving from a "Public" context to a "Private/Local" context.

### Q4: Can CORS protect your API from a `curl` request?

> **Answer:** No. **CORS is a browser-side security feature.** It only protects users from malicious scripts running _inside_ their browser. A command-line tool like `curl`, or a server-side script, can bypass CORS completely by simply not honoring the protocol.
>
> - **The Takeaway:** CORS is for **Cross-Site protection**, not **API protection**. For API security, you must use Authentication (API Keys/JWT) and Rate Limiting.

### Q5: What does the Same-Origin Policy (SOP) actually block—and what does it allow?

> **Answer:** SOP blocks **cross-origin reads**, not cross-origin writes or embedding.
>
> - **Blocked:** JavaScript cannot read response bodies from cross-origin `fetch()`/`XHR` calls, read `iframe.contentWindow.document`, extract pixels from a cross-origin-tainted `<canvas>`, or access another origin's `localStorage`, `IndexedDB`, or cookies.
> - **Allowed:** Browsers still allow cross-origin **writes** (links, redirects, `<form>` submissions) and **embedding** (`<img>`, `<script>`, `<link>`, `<iframe>`).
> - **Staff Nuance:** For simple requests, the browser **still sends the request** to the server; SOP only stops the calling script from reading the response. This is why **CSRF defenses** (CSRF tokens, `SameSite` cookies) remain mandatory even when CORS is strict.

### Q6: Why can't `evil.test` read your bank balance—and when can it?

> **Answer:** By default, if you are logged into `https://bank.com` and visit `https://evil.test`, `evil.test` can trigger a `fetch("https://bank.com/api/balance", { credentials: "include" })`—and the browser may even send your session cookie—but **SOP blocks `evil.test` from reading the response body**.
>
> `evil.test` **can** read your bank balance only if one of these boundaries fails:
>
> 1. **Misconfigured CORS on `bank.com`:** `bank.com` reflects the incoming `Origin` header (`Access-Control-Allow-Origin: https://evil.test`) together with `Access-Control-Allow-Credentials: true`.
> 2. **XSS on `bank.com`:** An attacker injects JavaScript into `bank.com`. The script runs inside `bank.com`'s origin, so SOP grants it full same-origin read access (and bypasses CSRF tokens).
> 3. **Cross-Origin Script/Message Leaks:** `bank.com` exposes sensitive data via a `<script>`-embeddable endpoint (legacy JSONP callback) or calls `window.postMessage(balance, "*")` without restricting the target origin.

### Q7: What is JSONP, and why is it a security risk?

> **Answer:** **JSONP (JSON with Padding)** is a pre-CORS workaround that bypassed SOP's read block by abusing the fact that **`<script>` tags are embeds, and SOP allows embeds**.
>
> Instead of returning raw JSON, the server wraps the JSON in a JavaScript function call named by a query parameter (e.g., `?callback=steal`):
>
> ```html
> <!-- On evil.test -->
> <script>
>   function steal(data) {
>     console.log('Stolen balance:', data.balance);
>   }
> </script>
> <!-- Browser sends Alice's cookies and executes the returned JS -->
> <script src="https://bank.com/api/balance?callback=steal"></script>
> ```
>
> `bank.com` responds with `steal({ "balance": 10000 })`, which the browser executes directly in `evil.test`'s context.
>
> - **Why it's dangerous:** Any site can embed the `<script>` tag and read authenticated data (Cross-Site Script Inclusion / XSSI). Unsanitized `callback` names also create **XSS** on `bank.com`.
> - **Modern Replacement:** Always return pure `application/json` (with `X-Content-Type-Options: nosniff`) and use **CORS** instead of JSONP.

---

## Summary Cheat Matrix

| Scenario / Requirement           | Behavior / Mechanism                   | Recommended Action                                                                                 |
| :------------------------------- | :------------------------------------- | :------------------------------------------------------------------------------------------------- |
| Cross-origin `fetch()` read      | Blocked by SOP by default              | Return `Access-Control-Allow-Origin` + `Vary: Origin`.                                             |
| Cross-origin cookies / auth      | Blocked unless opted in                | Set `credentials: 'include'`, `Access-Control-Allow-Credentials: true`, and exact origin (no `*`). |
| Cross-origin `<form>` POST       | **Allowed** by SOP (CSRF risk)         | Enforce CSRF tokens and `SameSite=Lax` (or `Strict`) cookies.                                      |
| Cross-origin `<iframe>` embed    | **Allowed** by SOP (Clickjacking risk) | Set `Content-Security-Policy: frame-ancestors 'self'` or `X-Frame-Options: DENY`.                  |
| High preflight `OPTIONS` latency | Extra RTT per non-simple request       | Set `Access-Control-Max-Age: 7200` or proxy API under same origin.                                 |
| Cross-window / iframe messaging  | SOP blocks direct DOM access           | Use `window.postMessage(data, exactOrigin)` and verify `event.origin`.                             |
