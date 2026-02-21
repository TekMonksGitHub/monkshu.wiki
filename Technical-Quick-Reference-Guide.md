# Monkshu Technical Reference
AI Auto Generated  

**Version:** 3.00 (Latest Release)  
**Repository:** https://github.com/TekMonksGitHub/monkshu  
**License:** TekMonks Proprietary (see LICENSE file)  
**Stack:** Node.js · HTML5 · ES6 Modules · Web Components · JAMStack

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Backend Server](#2-backend-server)
   - [Bootstrap & Lifecycle](#21-bootstrap--lifecycle)
   - [API Registry](#22-api-registry)
   - [HTTP Transport Layer](#23-http-transport-layer)
   - [Security Pipeline](#24-security-pipeline)
   - [Server-Sent Events (SSE)](#25-server-sent-events-sse)
3. [Memory Architecture](#3-memory-architecture)
   - [Cluster Memory](#31-cluster-memory)
   - [Global Distributed Memory](#32-global-distributed-memory)
4. [Blackboard (Event Bus)](#4-blackboard-event-bus)
5. [Distributed Job Handler](#5-distributed-job-handler)
6. [Cryptography Module](#6-cryptography-module)
7. [Frontend Server](#7-frontend-server)
8. [Frontend Framework (`$$`)](#8-frontend-framework-)
9. [Web Component System](#9-web-component-system)
10. [Router](#10-router)
11. [Session Management](#11-session-management)
12. [API Manager (Frontend)](#12-api-manager-frontend)
13. [Internationalization (i18n)](#13-internationalization-i18n)
14. [Security Guard (Frontend)](#14-security-guard-frontend)
15. [Utility Libraries](#15-utility-libraries)
16. [API Registry Extensions](#16-api-registry-extensions)
17. [App Lifecycle](#17-app-lifecycle)
18. [Configuration Reference](#18-configuration-reference)

---

## 1. Architecture Overview

Monkshu is a full-stack JavaScript enterprise application server built entirely on Node.js with no external HTTP server dependencies. It is 100% JAMStack compliant and consists of three primary tiers:

```
┌──────────────────────────────────────────────────────┐
│                    MONKSHU STACK                     │
├─────────────────────┬────────────────────────────────┤
│   Frontend Server   │     Backend API Server         │
│   (Port 8080)       │     (Port 9090)                │
│   ─ HTTP server     │     ─ HTTP server              │
│   ─ Static files    │     ─ JWT/APIKey security      │
│   ─ Web Components  │     ─ API registry             │
│   ─ ES6 Modules     │     ─ Cluster memory           │
│   ─ PWA support     │     ─ Global dist. memory      │
│   ─ Mustache tmpl   │     ─ Blackboard (pub/sub)     │
│   ─ Cookieless sess │     ─ Distributed job handler  │
├─────────────────────┴────────────────────────────────┤
│              Desktop (Electron)                      │
│              Mobile (iOS / Android)                  │
└──────────────────────────────────────────────────────┘
```

**Key design principles:**

- **Zero external runtime dependencies** beyond base Node.js (only Mustache and Pako for HTML templating/compression)
- **Cookieless sessions** on the frontend — defeats all cookie-based and cross-site attacks
- **JWT + API key** security natively supported
- **Internet-scale distributed memory** via the Global Memory module and Blackboard pub/sub system
- **Standards-compliant Web Components** — no custom framework, uses W3C Custom Elements API

---

## 2. Backend Server

### 2.1 Bootstrap & Lifecycle

**File:** `backend/server/server.js`  
**Entry function:** `bootstrap()`

The server initialises subsystems in strict sequential order:

| Step | Subsystem | Description |
|------|-----------|-------------|
| 1 | Logger | Global log initialisation from `conf/server.json → logfile` |
| 2 | Cluster Memory | In-process IPC-based cluster memory (`clustermemory.js`) |
| 3 | Network Check | Monitors network connectivity (`netcheck.js`) |
| 4 | Queue Executor | Initialises the serialised async queue (`queueExecutor.js`) |
| 5 | App List | Scans `APPROOTDIR` for installed apps (`app.js → initSync()`) |
| 6 | API Registry | Reads `conf/apiregistry.json` and all app-level registries (`apiregistry.js → initSync()`) |
| 7 | Blackboard | Initialises the distributed pub/sub event bus (`blackboard.js`) |
| 8 | Distributed Job Handler | Sets up cluster job execution and voting (`distributedjobhandler.js`) |
| 9 | Transport Loop | Starts the HTTP(S) server, wires `onConnect`, `onData`, `onReqEnd` handlers |
| 10 | Global Memory | Connects to the internet-scale distributed memory grid (`globalmemory.js`) |
| 11 | Inter-Server IPC | Sets up sticky-session routing via Blackboard |
| 12 | App Init | Calls `initSync()` on each app's own `lib/app.js` |

**`doService(data, servObject, headers, url)`**

The main request-handling function. Resolves the URL to an API module, decodes the incoming data via the decoder pipeline, performs security checks, and calls `apiModule.doService(jsonObj, servObject, headers, url, apiconf)`. Returns an object `{code, respObj, reqObj}` where code maps to HTTP status codes (200, 401, 403, 404, 429, 500, 504, 999).

**Sticky Server Routing**

When a request carries the header `x_monkshu_serverid` that does not match the current server's stamp, the request is forwarded via the Blackboard IPC to the targeted server instance using `_getResponseViaInternalIPC()`.

**`module.exports`:** `{ bootstrap, doService }`

---

### 2.2 API Registry

**File:** `backend/server/lib/apiregistry.js`

The API Registry is the core routing and middleware manager for all backend endpoints. It maintains a map of URL paths to file paths in `CLUSTER_MEMORY` (shared across all Node.js worker processes).

**Initialisation — `initSync(notVerbose?)`**

Reads `conf/apiregistry.json` (the base registry), then iterates all installed apps looking for `<appRoot>/conf/apiregistry.json` to merge app-level registries. Template tokens `{{app}}`, `{{server}}`, `{{server_lib}}`, and `{{server_apis}}` are substituted during merge.

After loading APIs, it loads four sorted middleware pipelines from JSON configuration files:

- **Decoders** — transform incoming request bodies
- **Encoders** — transform outgoing responses
- **Header Managers** — inject/mutate response headers
- **Security Checkers** — enforce JWT, API keys, and custom security

Each middleware module is loaded by priority (lower number = executes first).

**Key Methods**

`getAPI(url)` → `string | undefined`  
Resolves a URL path to an absolute filesystem path for the API module.

`getAPIConf(url)` → `object`  
Returns the query-string parameters of the registry entry as a parsed object (e.g. `{needsToken: "true", get: "false"}`).

`decodeIncomingData(url, data, headers, servObject)` → `object`  
Runs all decoders in priority order on the raw incoming data.

`encodeResponse(url, respObj, reqHeaders, respHeaders, servObject)` → `any`  
Runs all encoders in priority order on the response object.

`checkSecurity(url, req, headers, servObject, reason)` → `Promise<boolean>`  
Runs all security checkers in priority order. If `apiregentry.query.customSecurity` is set, additionally loads and runs named custom checkers registered via `addCustomSecurityChecker`.

`injectResponseHeaders(url, response, requestHeaders, responseHeaders, servObject, reqObj)`  
Runs all header managers in priority order.

`listAPIs()` → `string[]`  
Returns a clone of all registered URL paths.

`addAPI(path, apiregentry, app, inmem?)` → `Promise`  
Dynamically registers a new API. If `inmem` is false, serialises the change to the app's `apiregistry.json`.

`deleteAPI(path, app)` → `Promise`  
Removes an API registration from memory and disk.

`addCustomSecurityChecker(name, module)` / `removeCustomSecurityChecker(name)`  
Manages runtime-registered custom security checker modules.

`getExtension(name)` → module  
Loads an extension from `lib/apiregistry_extensions/<name>.js`.

**`module.exports`:**
```
{initSync, getAPI, getAPIConf, listAPIs, addAPI, editAPI, deleteAPI,
 decodeIncomingData, checkSecurity, injectResponseHeaders, encodeResponse,
 getExtension, ENV: {CUSTOM_SECURITY_CHECKERS: {}},
 addCustomSecurityChecker, removeCustomSecurityChecker}
```

---

### 2.3 HTTP Transport Layer

**File:** `backend/server/lib/http_server.js`

The transport is pluggable. The server reads `CONSTANTS.TRANSPORT` to determine which transport module to load. The transport must implement:

| Hook | Signature | Description |
|------|-----------|-------------|
| `onConnect` | `(url, headers, servObject)` | New connection established |
| `onData` | `(url, chunk, servObject)` | Incoming data chunk received |
| `onReqEnd` | `(url, headers, servObject)` | Request fully received |
| `onConnectionClose` | `(url, headers, servObject)` | Connection closed |
| `statusOK` | `(headers, servObject)` | Send HTTP 200 |
| `statusNotFound` | `(servObject)` | Send HTTP 404 |
| `statusUnauthorized` | `(servObject)` | Send HTTP 401/403 |
| `statusThrottled` | `(servObject)` | Send HTTP 429 |
| `statusTimeOut` | `(servObject)` | Send HTTP 504 |
| `statusInternalError` | `(servObject, error)` | Send HTTP 500 |
| `write` | `(data, servObject, encoding?, flush?)` | Write response data |
| `end` | `(servObject, data?)` | End the response |
| `destroy` | `(servObject)` | Immediately close/destroy the connection |
| `blacklistIP` | `(ip)` | Add IP to transport-level blocklist |
| `whitelistIP` | `(ip)` | Add IP to transport-level allowlist |
| `getSerializableServObject` | `(servObject)` | Produce a JSON-serialisable form |
| `inflateServObject` | `(serialised)` | Reconstruct from serialised form |

---

### 2.4 Security Pipeline

**File:** `backend/server/lib/apiregistry_extensions/`

Security is applied as a composable pipeline. Built-in extensions include:

**`jwttokenmanager.js`**  
Handles JWT token issuance and validation. When `addsToken` is present in the API conf (e.g. `addsToken=sub:access`), the module creates and signs a JWT and injects it into the response headers. When `needsToken=true`, it validates the Bearer token on the incoming request.

**`apikeychecker.js`**  
Validates that the request carries a valid API key header. Key is configured per-endpoint or globally.

**`jsondecoderencoder.js`**  
Parses incoming JSON body and serialises outgoing response objects.

**`urlquerydecoder.js`**  
Merges URL query string parameters into the request JSON object.

**`encryptedbodydecoderencoder.js`**  
Supports AES-encrypted request/response bodies for end-to-end encryption.

**`jsonresponseheaderinjector.js`** / **`customresponseheaderinjector.js`**  
Inject standard or custom headers into every response.

The `checksec_immediate` API conf flag causes security to be evaluated as early as `onConnect` — before the body is received — dropping insecure connections instantly.

---

### 2.5 Server-Sent Events (SSE)

SSE endpoints are defined by setting `sse=true` in the API registry entry. When a connection is received to an SSE endpoint:

1. Security is checked immediately against URL parameters
2. The HTTP response is opened with `content-type: text/event-stream` headers
3. An interval (`sseint` config or URL param, default 10 seconds) calls `apiModule.doSSE(jsonObj, sseEventSender, servObject, headers, url, apiconf)`
4. The `sseEventSender` function wraps payloads in the standard SSE `event:`, `id:`, `data:` format
5. Optional keep-alive pings are sent based on `conf.sse_keepalive`
6. On disconnect, `stopSSEIfSSEEndpoint` clears all intervals and calls `apiModule.endSSE(...)` if implemented

**`respondviasse` mode:** For long-running regular API calls that would timeout, setting `respondviasse=true` in the API conf causes the server to immediately return a `{requestid}` response, run the API asynchronously, and store the result in `CLUSTER_MEMORY`. The frontend polls via an SSE endpoint using that `requestid`.

---

## 3. Memory Architecture

### 3.1 Cluster Memory

**File:** `backend/server/lib/clustermemory.js`  
**Global:** `global.CLUSTER_MEMORY`

Provides shared memory across all worker processes in a Node.js cluster (vertical scaling). All inter-worker communication uses the Node.js `process.send` / `process.on("message")` IPC mechanism.

**`init()`**  
Registers message listeners and replicates memory from peer workers. Sets `global.CLUSTER_MEMORY = this`.

**`set(key, value, ensureReplicated?, replicationTimeout?)`**  
Broadcasts the set operation to all workers via IPC. If `ensureReplicated` is true, returns a Promise that resolves only after all workers have acknowledged the update.

**`get(key)`** → `any`  
Returns the current value from the local worker's memory snapshot. Note: since this is a snapshot, `set` must be called explicitly to propagate changes — the object returned is not a live reference.

---

### 3.2 Global Distributed Memory

**File:** `backend/server/lib/globalmemory.js`  
**Global:** `global.DISTRIBUTED_MEMORY`

An internet-scale fault-tolerant distributed memory store. This is **not a cache** — nothing is evicted. Entries persist until explicitly overwritten. Supports clusters spanning multiple datacentres, cloud providers, and geographies.

**Synchronisation Protocol**

On startup, a node publishes a `GET_MEM_OFFERS` broadcast. Other replication-enabled nodes respond with `MEM_OFFER`. The first offer is accepted and a full memory transfer is performed via `SET_MEM_FROM_SYNC`. If no full-sync offer is received within the retry window, partial sync offers are used by requesting all nodes to re-publish their memory as individual `SETMEM` operations.

Replication nodes additionally persist memory to a replay log file (via `objectwatcher.js`) to survive hard restarts.

**API**

`init()` → `Promise`  
Initialises the module, connects to the Blackboard, and initiates sync. If `conf.startupWaitsForSync` is true, the returned Promise does not resolve until memory is confirmed in sync.

`set(key, value)`  
Publishes the key-value pair via Blackboard to all cluster members worldwide. Uses last-write-wins semantics based on `Date.now()` timestamps.

`get(key, initIfUndefined?)` → `any`  
Returns the value from local memory. If not found and `initIfUndefined` is provided, sets and returns that value.

`listen(key, cb)`  
Registers a listener callback invoked whenever the given key is updated anywhere in the cluster.

`listenMemInSync(listener)`  
Registers a callback invoked when the local node's memory comes into sync with the cluster.

`isMemoryInSync()` → `boolean`

**`module.exports`:** `{init, set, get, listen, listenMemInSync, isMemoryInSync}`

---

## 4. Blackboard (Event Bus)

**File:** `backend/server/lib/blackboard.js`  
**Global:** `global.BLACKBOARD`

The Blackboard is a globally distributed publish/subscribe event bus that propagates messages across the local Node.js cluster and across geographically distributed replica servers via HTTP/HTTPS.

**`init()`**  
Wires IPC message listeners for intra-cluster propagation, registers a conf-update subscriber, and starts the cluster health-check interval.

**`publish(topic, payload, options?)` → `Promise`**

Publishes to all cluster members and all configured replicas.

Options flags (set as keys on the options object):

| Flag | Constant | Effect |
|------|----------|--------|
| `LOCAL_ONLY` | `blackboard.LOCAL_ONLY` | Only the current process |
| `LOCAL_CLUSTER_ONLY` | `blackboard.LOCAL_CLUSTER_ONLY` | Current vertical Node.js cluster only |
| `EXTERNAL_ONLY` | `blackboard.EXTERNAL_ONLY` | All external replicas only, skip local |
| `NOT_LOCAL_ONLY` | `blackboard.NOT_LOCAL_ONLY` | All except the current process |

**`subscribe(topic, callback, options?)`**  
Registers a callback function for the given topic.

**`unsubscribe(topic, callback)`**  
Removes a previously registered subscription.

**`requestReply(topic, payload, options?, timeout?)` → `Promise`**  
Publishes a request and awaits a single reply on the internal reply topic.

Replica addresses are configured in `conf/blackboard.json → replicas` as `"host:port"` strings. The Blackboard automatically tracks replica online/offline status and skips unreachable nodes.

---

## 5. Distributed Job Handler

**File:** `backend/server/lib/distributedjobhandler.js`

Ensures a given job (identified by a unique `jobid`) executes exactly once across the entire cluster, preventing duplicate computation in scaled deployments.

**`init()`**  
Subscribes to voting and result-retrieval topics on the Blackboard.

**`runJob(jobid, functionToRun, options?, runLocallyOnErrors?, result_timeout?)` → `Promise<result | null>`**

Distributed execution flow:
1. If a cached result for `jobid` exists, return it immediately
2. Broadcast a vote request to all cluster members
3. The member that wins the vote (based on timestamp + random tiebreaker) executes `functionToRun()` and broadcasts the result
4. Losing members poll for the result via Blackboard

If polling times out and `runLocallyOnErrors` is true, the job is run locally as a fallback.

**Options:**

| Constant | Value | Description |
|----------|-------|-------------|
| `exports.LOCAL_CLUSTER` | 0 | Run within the local vertical cluster only |
| `exports.DISTRIBUED_CLUSTER` | 1 | Run across all distributed nodes |

**`registerJobFunctions(jobsignature, {voteTSGenerator, randomTSGenerator})`**  
Override the default time-based voting algorithm with custom vote weight generators (e.g. CPU-load based).

**`unregisterJobFunctions(jobsignature)`**

---

## 6. Cryptography Module

**File:** `backend/server/lib/crypt.js`

AES-based symmetric encryption/decryption. Configuration (key and algorithm) is loaded from `conf/crypt.json`.

**`encrypt(textOrBuffer, key?, ivIn?, asBinary?, crypt_algo?)` → `string | Buffer`**

Encrypts using AES (default `aes-256-ctr`). The key is MD5-hashed to produce a 32-byte key. If no IV is provided, a random 16-byte IV is generated and appended to the output (last 16 bytes of the result). Returns a HEX string unless `asBinary` is true.

**`decrypt(textOrBuffer, key?, ivIn?, asBinary?, crypt_algo?)` → `string | Buffer`**

Decrypts AES ciphertext. If no `ivIn` is provided, the IV is read from the last 16 bytes of the input. Returns a UTF-8 string unless `asBinary` is true.

**`getCipher(key?, iv?)` → `Cipher`**  
Returns a raw Node.js cipher object for streaming encryption.

**`getDecipher(key?, iv?)` → `Decipher`**  
Returns a raw Node.js decipher object for streaming decryption.

**CLI usage:**
```sh
node crypt.js encrypt "my secret text" [optional-key]
node crypt.js decrypt "hexencodedciphertext" [optional-key]
```

**`module.exports`:** `{encrypt, decrypt, getCipher, getDecipher}`

---

## 7. Frontend Server

**Files:** `frontend/server/server.js`, `frontend/server/cluster.js`

The frontend server is a Node.js HTTP server responsible for serving static assets (HTML, CSS, JS, images), Web Component definitions, and framework modules. It runs independently of the backend API server.

**Extensions** (`frontend/server/ext/`):

| Extension | Description |
|-----------|-------------|
| `ipblocker.js` | IP-level blocklist/allowlist enforcement |
| `rewriteurl.js` | URL rewriting rules |
| `redirect.js` | HTTP redirect rules |
| `diskcache.js` | On-disk caching of served content |
| `httpverbs.js` | HTTP verb enforcement per route |
| `proxy.js` | Reverse proxy support for specific paths |

**Libraries** (`frontend/server/lib/`):

| Library | Description |
|---------|-------------|
| `utils.js` | Server-side utility functions |
| `httpClient.js` | Internal HTTP client for proxy use |
| `crypt.js` | Server-side cryptography |
| `processargs.js` | CLI argument processing |
| `Logger.js` | Server-side logger |

---

## 8. Frontend Framework (`$$`)

**File:** `frontend/framework/js/$$.js`

`$$` is the global namespace object for the Monkshu frontend framework, available on `window.$$`. It provides the bootstrap entry point and utility functions used throughout applications.

**`$$.boot(appPath?, confPath?, addwebbundle?, preventDualBoot?)`** → `Promise`  
The main entry point for every Monkshu application. Loads web bundle support (if `addwebbundle` is true), then calls `bootstrapMonkshu()` and `bootstrapApp()` from `bootstrap.mjs`.

**`$$.ready(callback)`**  
Calls `callback` when the DOM is ready (equivalent to `DOMContentLoaded`).

**`$$.import(url, scope?)`** → `Promise`  
Dynamically imports an ES6 module and merges its exports into the given scope (defaults to `window`).

**`$$.require(url, targetDocument?, nocache?, corsMode?)`** → `Promise`  
Loads a legacy (non-module) JavaScript file by injecting it into the document `<head>`. Caches scripts in `$$.__loadedJS` to prevent re-execution. Pass `nocache=true` to force reload.

**`$$.requireCSS(url, nocache?)`** → `Promise`  
Injects a `<link>` stylesheet element. Caches in `$$.__loadedCSS`.

**`$$.requireJSON(url, nocache?, corsMode?)`** → `Promise<object>`  
Fetches and parses JSON. Caches in `$$.__loadedJSON`.

**`$$.requireText(url, nocache?, corsMode?)`** → `Promise<string>`  
Fetches plain text content. Caches in `$$.__loadedText`.

**`$$.importPlugin(url, nocache?)`** → `Promise`  
Dynamically imports a module as a plugin, registering it on `$$[moduleName]`.

**`$$.getRootAppName()`** → `string`  
Extracts the app name from the current URL pathname.

**`$$.isMobile()`** → `boolean`  
Detects mobile user agent.

**`$$.isPortraitScreen()`** → `boolean`

**`$$.getOS()`** → `"ios" | "android" | "macos" | "windows" | "linux" | "unknown"`

**`$$.setSlowNetwork(flag)` / `$$.isSlowNetwork()`**  
Flag for slow network mode (affects framework behaviour).

**`$$.copyTextToClipboard(text, mime?)`** → `Promise`  
Copies text or binary data to the clipboard using the Clipboard API.

**`$$.isDualBoot()`** → `boolean`  
Returns true if `$$.boot` has already been called in the current page.

---

## 9. Web Component System

**File:** `frontend/framework/js/monkshu_component.mjs`

Monkshu implements 100% standards-compliant W3C Custom Elements. All components must call `register()` to be activated.

**`register(name, htmlTemplate, module)`**

Registers a Web Component. `name` must be a valid custom element name (e.g. `my-component`). `htmlTemplate` is a URL to the component's HTML template file. `module` is the component's JavaScript module object.

After registration, the module is augmented with the following methods:

**Data Binding**

| Method | Description |
|--------|-------------|
| `bindData(data, id?)` | Re-renders the component with new data. Calls `module.dataBound` hook if defined. |
| `bindDataByHost(host, data)` | Binds data using a host element reference |
| `bindDataByContainedElement(element, data)` | Binds using any contained element |
| `getData(id?)` | Returns current component data |
| `setData(hostID, data)` | Sets data without re-rendering |

**Element Access**

| Method | Description |
|--------|-------------|
| `getHostElementByID(id)` | Gets the host custom element by its `id` attribute |
| `getHostElement(element)` | Gets the host from any contained element |
| `getHostElementID(element)` | Returns the host's `id` |
| `getShadowRootByHost(host)` | Gets the shadow root for a host element |
| `getAllElementInstances()` | Returns all rendered instances |

**Memory**

| Method | Description |
|--------|-------------|
| `getMemory(id?)` | In-page per-instance memory object |
| `clearMemory(id?)` | Clears in-page memory |
| `getSessionMemory(id?)` | Session-persistent per-instance memory |
| `clearSessionMemory(id?)` | Clears session memory |

**Lifecycle**

| Hook | When Called |
|------|-------------|
| `elementPrerender(host, isInitialRender)` | Before every render |
| `elementConnected(host)` | When element is added to DOM |
| `elementRendered(host, isInitialRender)` | After every render |
| `dataBound(element, data)` | Just before `bindData` renders |

**`render(initialRender?)`**  
Calls `router.loadHTML(htmlTemplate, data)` to inflate the Mustache template, then uses `diffDOM` for efficient DOM patching on subsequent renders. Security guard role checks are applied before rendering.

**`trueWebComponentMode`**  
Set to `true` for full Shadow DOM isolation. Set to `false` to render without Shadow DOM (content is accessible from the parent document).

**`module.reload(id?)`**  
Clears memory and re-invokes `elementConnected` + `render`.

**`getComponentPath(meta)`**  
Returns the base URL path of the component (useful for relative asset references in component code).

---

## 10. Router

**File:** `frontend/framework/js/router.mjs`

The Monkshu router manages single-page navigation, Mustache template rendering, history management, load balancing, and PWA support.

**`init()`**  
Reads router configuration from `conf/app.json → router`. Called by bootstrap.

**`navigate(url, dontEncode?)`**  
Changes `window.location` to the given URL. Applies URL rewriting rules and load balancing before navigation.

**`loadPage(url, dataModels?, dontDecode?, pushstate?)` → `Promise`**  
Loads a page into the current browser tab without a full navigation. Inflates the page's HTML using Mustache with provided data models. Applies page-load function hooks, security guard checks, and pushes state to browser history.

URL encoding: page URLs are Base64-encoded into the `"."` query parameter for clean history management. The router transparently decodes these on load.

**`loadHTML(url, dataModels?)` → `Promise<string>`**  
Fetches HTML content and renders it through the Mustache template engine with i18n, session data, and provided data models as rendering context.

**`getMustache()` → `Promise<Mustache>`**  
Returns the Mustache rendering engine instance.

**`back()`**  
Navigates to the previous page in the router's session history.

**`reload()`**  
Reloads the current page (saves transient data to session to survive the reload).

**`addPageLoadListener(func)` / `addPageDataListener(func)` / `addURLRewriter(func)`**  
Extensibility hooks: called on every page load, data resolution, or URL processing respectively.

**`setAppAsPWA(timeout?, appName?, manifestdata?)` → `Promise`**  
Registers the app as a Progressive Web App, creates the web manifest, adds the service worker, and sets up version-check notifications.

**`getCurrentAppName()` / `isInHistory(url)` / `encodeURL(url)` / `decodeURL(url)`**  
Router utilities for app name detection, history inspection, and URL codec.

**`getBalancedURL(url)`**  
Applies the registered load balancer (if any) to produce a backend URL.

---

## 11. Session Management

**File:** `frontend/framework/js/session.mjs`

Provides cookieless HTML5 session support using `sessionStorage` with an in-memory proxy for same-tab consistency.

All session values are serialised via `JSON.stringify` and deserialised via `JSON.parse`. Returned values are wrapped in ES6 `Proxy` objects so that nested mutations (e.g. `session.get("obj").nested.key = value`) automatically persist back to `sessionStorage`.

**`session.set(key, item)`**  
Stores `item` under `key` in both the in-memory hash and `sessionStorage`.

**`session.get(key, initIfUndefined?)` → `Proxy<value> | undefined`**  
Retrieves a value. If `initIfUndefined` is provided and the key is not present, returns a proxy wrapping `initIfUndefined` (but does **not** store it — use `set` to persist).

**`session.remove(key)`**  
Removes key from both memory and `sessionStorage`.

**`session.destroy()`**  
Clears all session data (`sessionStorage.clear()`).

**`session.contains(key)`** → `boolean`

**`session.keys()`** → `string[]`

---

## 12. API Manager (Frontend)

**File:** `frontend/framework/js/apimanager.mjs`

The frontend API Manager handles JWT token management, API key injection, GZIP compression of POST bodies, response caching, retries, and SSE-based long-poll responses.

**`rest(urlOrOptions, type, req, sendToken?, extractToken?, canUseCache?, dontGZIP?, sendErrResp?, timeout?, headers?, provideHeaders?, retries?, sseURL?)` → `Promise<object | null>`**

The primary API call method. Can accept all parameters positionally or as a single options object.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `urlOrOptions` | — | URL string or options object |
| `type` | — | HTTP verb: `"GET"`, `"POST"`, etc. |
| `req` | — | Request body object |
| `sendToken` | `false` | Send JWT. `true` sends access token; `{type: "..."}` sends specific token type |
| `extractToken` | `false` | Extract and store JWT from response headers |
| `canUseCache` | `false` | Use cached response if available |
| `dontGZIP` | `false` | Disable Pako GZIP compression of POST body |
| `sendErrResp` | `false` | Return error object instead of null on failure |
| `timeout` | `300000` | Request timeout in milliseconds |
| `headers` | `{}` | Additional headers |
| `provideHeaders` | `false` | Return `{response, headers}` instead of just response |
| `retries` | `0` | Number of retry attempts |
| `sseURL` | `false` | SSE endpoint URL for long-running API responses |

**`restBlob(urlOrOptions, filename, ...)` → `Promise<Blob>`**  
Downloads a binary file.

**`registerAPIKeys(keys, keyHeader)`**  
Registers a map of URL patterns to API keys. `"*"` matches all URLs. The key header name is configurable (e.g. `"X-API-Key"`).

**`getJWTToken(type?)` → `string | null`**  
Returns the stored JWT token of the given type from session storage.

---

## 13. Internationalization (i18n)

**File:** `frontend/framework/js/i18n.mjs`

The i18n module loads language bundles from per-app `i18n/i18n_<language>.mjs` files and makes them available to Mustache templates as the `{{i18n.Key}}` namespace.

**`i18n.init(appPathsIn)`**  
Registers one or more application paths to search for i18n bundles.

**`i18n.addPath(additionalPath)`**  
Adds a path at runtime and marks the cache for reload.

**`i18n.get(key, language?, refresh?)` → `Promise<string>`**  
Returns the translation for `key` in `language` (defaults to session language).

**`i18n.getRendered(key, data, language?, refresh?)` → `Promise<string>`**  
Returns the translation rendered through Mustache with `data`.

**`i18n.getI18NObject(language?, refresh?)` → `Promise<object>`**  
Returns the full i18n bundle object for the given language.

**`i18n.setI18NObject(language, i18n)`**  
Merges additional translations into the in-session cache for a language.

**`i18n.getSessionLang()` / `i18n.setSessionLang(lang)`**  
Gets/sets the current language code in session storage.

Bundle format (e.g. `i18n_en.mjs`):
```js
export const i18n = {
    "Title": "My Application",
    "Greeting": "Hello, {{name}}!"
}
```

---

## 14. Security Guard (Frontend)

**File:** `frontend/framework/js/securityguard.mjs`

Role-based access control for frontend pages and components.

**`securityguard.setPermissionsMap(map)`**  
Sets the role → allowed-URL-list mapping. Example:
```js
{
    user:  ["/apps/myapp/dashboard.html", "/apps/myapp/profile.html"],
    guest: ["/apps/myapp/login.html"]
}
```

**`securityguard.setCurrentRole(role)`**  
Stores the active role in session storage.

**`securityguard.getCurrentRole()`** → `string`

**`securityguard.isAllowed(pageOrComponentName)`** → `boolean`  
Returns true if the current role has access to the given page URL or component name.

Components using the `roles` attribute in their HTML declaration are automatically protected:
```html
<my-component roles="user admin"></my-component>
```
Components will not render if `securityguard.isAllowed(name)` returns false.

---

## 15. Utility Libraries

### Backend — `backend/server/lib/utils.js`

Key utilities available on the backend:

`generateUUID(withDashes?)` → `string`  
Generates a RFC-compliant UUID.

`getLocalIPs()` → `string[]`  
Returns all local network interface IP addresses.

`requireWithDebug(modulePath, debugMode)` → module  
Loads a module with cache-busting when `debugMode` is true (enables hot reload without server restart).

`escapedSplit(str, delimiter)` → `string[]`  
Splits a string on `delimiter` while respecting escaped characters.

`setIntervalImmediately(fn, interval)` → `timer`  
Like `setInterval` but invokes `fn` immediately on first call.

### Frontend — `frontend/framework/js/util.mjs`

`util.clone(obj)` → `object`  
Deep-clones an object via `JSON.parse(JSON.stringify(...))`.

`util.getExtension(filename)` → `string`  
Returns the file extension.

`util.base64ToUint8Array(base64)` → `Uint8Array`

`util.sleep(ms)` → `Promise`

---

## 16. API Registry Extensions

Located in `backend/server/lib/apiregistry_extensions/`. Extensions are loaded and sorted by priority. Lower numeric priority executes first.

| Extension | Description |
|-----------|-------------|
| `jsondecoderencoder.js` | JSON parse/stringify for request bodies and responses |
| `urlquerydecoder.js` | Merges URL query params into request JSON |
| `jwttokenmanager.js` | JWT issuance and validation |
| `apikeychecker.js` | API key header enforcement |
| `encryptedbodydecoderencoder.js` | AES request/response body encryption |
| `jsonresponseheaderinjector.js` | Injects standard JSON content-type headers |
| `customresponseheaderinjector.js` | Injects custom headers defined in API conf |

To add a custom extension, create the module in `lib/apiregistry_extensions/` and register it in the appropriate decoders/encoders/securitycheckers/headermanagers JSON configuration file with a priority value.

---

## 17. App Lifecycle

**File:** `backend/server/lib/app.js`

**`initSync()`**  
Scans all directories in `CONSTANTS.APPROOTDIRS` (or `CONSTANTS.APPROOTDIR`) and builds the `appRoots` array. Calls `initAppsSync(true)` for pre-initialisation of apps before the transport is started.

**`initAppsSync(preInit?)`**  
Iterates all discovered apps. If an app has a `lib/app.js` file:
- If `preInit=true`: calls `appThis.preinitSync(app, appPath)` if defined
- If `preInit=false`: calls `appThis.initSync(app, appPath)` if defined

**`getApps()`** → `Array<{appName: appPath}>`

**`getAppPath(app)`** → `string | undefined`  
Returns the filesystem path for a named app.

**App `lib/app.js` contract:**
```js
exports.preinitSync = (appName, appPath) => { /* called before transport starts */ }
exports.initSync = (appName, appPath) => { /* called after transport and global memory are ready */ }
```

---

## 18. Configuration Reference

### `backend/server/conf/server.json`

| Key | Description |
|-----|-------------|
| `logfile` | Log filename (relative to `LOGDIR`) |
| `debug_mode` | Enables hot-reload of API modules on every request |
| `drop_insecure_immediately` | Performs security checks at `onConnect` phase |
| `sse_keepalive` | Interval in ms for SSE keep-alive pings (0 = disabled) |

### `backend/server/conf/blackboard.json`

| Key | Description |
|-----|-------------|
| `replicas` | Array of `"host:port"` strings for distributed replicas |
| `secure` | Use HTTPS for replica communication |
| `cluster_check_interval_ms` | How often to check replica availability |
| `fastcache_timeout` | TTL for the deduplication fast cache |

### `backend/server/conf/globalmemory.json`

| Key | Description |
|-----|-------------|
| `logfile` | Replay log filename |
| `replication_node` | If true, this node participates as a memory replication source |
| `syncTimeout` | Milliseconds to wait for sync offers before retrying |
| `syncRetries` | Number of sync-offer retry attempts |
| `startupWaitsForSync` | If true, `init()` Promise waits until memory is in sync |
| `partialSyncCheckInterval` | How often to check partial sync completion |
| `partialSyncMaxWait` | Max ms to wait for a partial offer server to complete |

### `backend/server/conf/crypt.json`

| Key | Description |
|-----|-------------|
| `key` | Default encryption key |
| `crypt_algo` | AES algorithm string (e.g. `"aes-256-ctr"`) |

### `backend/server/conf/apiregistry.json`

Map of URL path → API file path with optional query parameters:

```json
{
    "/apis/login": "apps/myapp/apis/login.js?needsToken=false&addsToken=sub:access",
    "/apis/data": "apps/myapp/apis/data.js?needsToken=true&get=false"
}
```

Common query parameters:

| Parameter | Description |
|-----------|-------------|
| `needsToken=true/false` | Whether a valid JWT is required |
| `addsToken=sub:type` | Issue a JWT of `type` with `sub` claim on success |
| `get=true` | Allow GET requests (default may be POST only) |
| `key=<apikey>` | Require this API key value |
| `sse=true` | This is an SSE endpoint |
| `sseint=<ms>` | SSE polling interval override |
| `respondviasse=true` | Run API async, return requestid, push result via SSE |
| `checksec_immediate=false` | Disable early security check for this endpoint |
| `customSecurity=name1,name2` | Comma-separated custom security checkers |
| `reloadOnDebug=false` | Disable module hot-reload in debug mode for this API |

---

*Documentation generated from source at commit depth 1. Repository: https://github.com/TekMonksGitHub/monkshu*
