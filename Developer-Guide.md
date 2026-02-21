# Monkshu Developer Guide 
Auto AI Generated

**The Modern Enterprise Application Server**  
Version 3.00 · Node.js · JAMStack · Web Components

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Prerequisites](#2-prerequisites)
3. [Installation](#3-installation)
4. [Project Structure](#4-project-structure)
5. [Setting Up Your First App](#5-setting-up-your-first-app)
6. [Writing Your First Backend API](#6-writing-your-first-backend-api)
7. [Securing APIs with JWT and API Keys](#7-securing-apis-with-jwt-and-api-keys)
8. [Building Frontend Pages](#8-building-frontend-pages)
9. [Creating Web Components](#9-creating-web-components)
10. [Calling APIs from the Frontend](#10-calling-apis-from-the-frontend)
11. [Routing and Navigation](#11-routing-and-navigation)
12. [Session Management](#12-session-management)
13. [Internationalization (i18n)](#13-internationalization-i18n)
14. [Role-Based Access Control](#14-role-based-access-control)
15. [Server-Sent Events (SSE)](#15-server-sent-events-sse)
16. [Using the Distributed Memory](#16-using-the-distributed-memory)
17. [Using the Blackboard Event Bus](#17-using-the-blackboard-event-bus)
18. [Building for Desktop with Electron](#18-building-for-desktop-with-electron)
19. [Progressive Web App (PWA) Support](#19-progressive-web-app-pwa-support)
20. [Running in Production](#20-running-in-production)
21. [Troubleshooting](#21-troubleshooting)

---

## 1. Introduction

Monkshu is an enterprise-grade full-stack JavaScript application server built on Node.js. It is designed to power web apps, mobile apps (iOS and Android), PWAs, and native desktop applications from a single unified codebase.

**What makes Monkshu different:**

- **Zero external dependencies at runtime.** Unlike most Node.js frameworks that require dozens of packages, Monkshu is deliberately self-contained. Only Mustache (for HTML templating) and Pako (for GZIP compression) are used externally. This means smaller attack surface, easier auditing, and no dependency hell.

- **Security by design.** Cookieless sessions on the frontend eliminate an entire class of cookie-based and cross-site attacks. JWT and API key management are built in, not bolted on.

- **Internet-scale distributed memory.** Monkshu includes a global distributed memory grid that can span multiple datacentres, cloud providers, and geographies — enabling you to build applications at the scale of Facebook or Google without a separate distributed cache/database layer.

- **True Web Components.** Monkshu uses the W3C Custom Elements API directly — you are not learning a proprietary widget system. Your components work in any modern browser without a build step.

- **JAMStack compliant.** The frontend is pure HTML5 + ES6 modules + Mustache templates. No JSX, no transpilation required.

---

## 2. Prerequisites

Before you begin, ensure you have:

- **Node.js** v16 or higher
- **npm** v7 or higher
- A terminal / command-line interface
- Basic familiarity with JavaScript (ES6+), HTML5, and REST APIs

No build tools are required — Monkshu runs directly from source.

---

## 3. Installation

**Clone the repository:**

```bash
git clone https://github.com/TekMonksGitHub/monkshu.git
cd monkshu
```

**Install dependencies:**

```bash
npm install
```

**Start both servers:**

```bash
# Start the backend API server (default port 9090)
cd backend/server
node server.js

# In a new terminal — start the frontend server (default port 8080)
cd frontend/server
node server.js
```

You should see `Server started.` in both terminals. Navigate to `http://localhost:8080` to verify the frontend is running.

**Using the startup scripts:**

```bash
# Linux / macOS
./monkshu.sh start

# Windows
monkshu.bat start
```

---

## 4. Project Structure

The top-level layout of Monkshu:

```
monkshu/
├── backend/
│   └── server/
│       ├── server.js          ← API server entry point
│       ├── cluster.js         ← Cluster mode launcher
│       ├── lib/               ← Core server libraries
│       ├── conf/              ← Server configuration files
│       └── apis/              ← Built-in core APIs
├── frontend/
│   ├── server/                ← Frontend HTTP server
│   └── framework/
│       ├── js/                ← Core framework modules ($$, router, session, etc.)
│       ├── 3p/                ← Third-party libraries (Mustache, Pako, diffDOM)
│       ├── conf/              ← Framework configuration
│       └── img/               ← Framework images
├── desktop/                   ← Electron desktop framework
├── build/                     ← Build scripts (web bundling, SSL, Electron)
└── createapp.sh               ← App scaffold helper script
```

Your application code lives **outside** the `monkshu/` directory and is linked in via symlinks. This keeps framework code cleanly separated from application code.

A typical project workspace looks like:

```
my-workspace/
├── monkshu/                   ← Framework (cloned from GitHub)
└── my-app/
    ├── backend/
    │   └── apps/
    │       └── my-app/        ← Your backend app
    │           ├── apis/      ← API handlers
    │           ├── conf/      ← apiregistry.json etc.
    │           └── lib/       ← App initialisation
    └── frontend/
        └── apps/
            └── my-app/        ← Your frontend app
                ├── components/
                ├── css/
                ├── i18n/
                ├── js/
                └── index.html
```

---

## 5. Setting Up Your First App

Use the provided scaffold script for the quickest start:

```bash
cd monkshu
./createapp.sh my-app /path/to/my-workspace
```

Or set it up manually:

**Step 1 — Create the directory structure:**

```bash
mkdir -p my-workspace/my-app/backend/apps/my-app/{apis,conf,lib}
mkdir -p my-workspace/my-app/frontend/apps/my-app/{components,css,i18n,js,img}
```

**Step 2 — Create the backend symlink:**

```bash
cd monkshu/backend/apps   # This directory is where Monkshu discovers apps
ln -s /path/to/my-workspace/my-app/backend/apps/my-app .
```

**Step 3 — Create the frontend symlink:**

```bash
cd monkshu/frontend/apps
ln -s /path/to/my-workspace/my-app/frontend/apps/my-app .
```

**Step 4 — Set the default frontend app:**

Edit `monkshu/frontend/framework/conf/default_app.json`:

```json
"my-app"
```

**Step 5 — Initialise the API registry:**

Create `my-workspace/my-app/backend/apps/my-app/conf/apiregistry.json`:

```json
{}
```

Your app is now discoverable by Monkshu. Restart both servers.

---

## 6. Writing Your First Backend API

Each API is a Node.js module that exports a `doService` function.

**Register the API** in `conf/apiregistry.json`:

```json
{
    "/apis/hello": "apps/my-app/apis/hello.js?needsToken=false"
}
```

**Create the API file** at `apis/hello.js`:

```js
/**
 * A simple hello world API.
 * Returns a greeting message.
 */
exports.doService = async (jsonReq, servObject, headers, url, apiconf) => {
    const name = jsonReq.name || "World";
    return { result: true, message: `Hello, ${name}!` };
};
```

**Test it:**

```bash
curl -X POST http://localhost:9090/apis/hello \
     -H "Content-Type: application/json" \
     -d '{"name": "Rohit"}'
```

Expected response:

```json
{
    "result": true,
    "message": "Hello, Rohit!"
}
```

**`doService` signature:**

```js
exports.doService = async (jsonReq, servObject, headers, url, apiconf) => { ... }
```

| Parameter | Description |
|-----------|-------------|
| `jsonReq` | Decoded request body as a JS object |
| `servObject` | Transport object — access `servObject.env.remoteHost`, etc. |
| `headers` | Request headers as a key-value object |
| `url` | The full request URL string |
| `apiconf` | The parsed query-string configuration from the registry entry |

**Return conventions:**

Always return an object. The framework treats these as standard response patterns:

```js
{ result: true, ... }   // Success
{ result: false, error: "description" }   // Handled failure
// Throwing an Error object triggers a 500 response
```

**Raw request handling:**

If your API needs to take over the response completely (e.g. for streaming or custom protocols), export `handleRawRequest` instead of `doService`:

```js
exports.handleRawRequest = async (jsonReq, servObject, headers, url, apiconf) => {
    // Write directly to servObject using the transport API
    // Return code 999 is used internally to skip automatic response sending
};
```

---

## 7. Securing APIs with JWT and API Keys

### JWT Tokens

Monkshu's JWT support is configured entirely via the API registry — no code changes needed.

**Issue a token on login:**

```json
{
    "/apis/login": "apps/my-app/apis/login.js?needsToken=false&addsToken=sub:access"
}
```

When `/apis/login` returns `{result: true, ...}`, the server automatically creates a signed JWT and injects it into the response headers. The `addsToken=sub:access` parameter means: create an `access` token using `sub` as the claim name.

**Protect a downstream API:**

```json
{
    "/apis/userdata": "apps/my-app/apis/userdata.js?needsToken=true"
}
```

Any request to `/apis/userdata` that doesn't carry a valid Bearer token in the `Authorization` header receives a 401 response — automatically, before your `doService` function is ever called.

### API Keys

Add `key=<yourkey>` to enforce API key verification:

```json
{
    "/apis/public": "apps/my-app/apis/public.js?needsToken=false&key=Mk6DAu4beAzqD6I63Z1jRgQ5WTDa6zQO"
}
```

The frontend API Manager handles automatic key injection when you register keys:

```js
apiman.registerAPIKeys({ "*": "Mk6DAu4beAzqD6I63Z1jRgQ5WTDa6zQO" }, "X-API-Key");
```

### Custom Security Checkers

For complex security logic (IP allowlists, rate limiting, custom token validation), implement a custom security checker:

```js
// lib/apiregistry_extensions/myipcheck.js

exports.initSync = (apireg) => { /* optional setup */ }

exports.checkSecurity = async (apiregentry, url, req, headers, servObject, reason) => {
    const clientIP = servObject.env.remoteHost;
    if (isBlocked(clientIP)) {
        reason.reason = `Blocked IP: ${clientIP}`;
        reason.code = 403;
        return false;
    }
    return true;
};
```

Register it in `conf/securitycheckers.json`:

```json
{
    "myipcheck": 50
}
```

Or attach it to a specific API dynamically:

```js
APIREGISTRY.addCustomSecurityChecker("myipcheck", require("./myipcheck"));
```

Then reference it in the registry:

```json
{
    "/apis/sensitive": "apps/my-app/apis/sensitive.js?needsToken=true&customSecurity=myipcheck"
}
```

---

## 8. Building Frontend Pages

Frontend pages are standard HTML files that use Mustache templating and load Monkshu components.

**Minimum `index.html` (app entry point):**

```html
<!doctype html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My App</title>
    <script type="text/javascript" src="/framework/js/$$.js"></script>
    <script type="text/javascript">
        $$.boot(new URL("./", window.location));
    </script>
</head>
</html>
```

`$$.boot()` loads the framework, initialises your `application.mjs`, and calls its `init()` and `main()` functions.

**A page file (`dashboard.html`):**

```html
<!doctype html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{{i18n.DashboardTitle}}</title>
    <script type="module">
        import { my_dashboard } from "./components/my-dashboard/my-dashboard.mjs";
        my_dashboard.register();
    </script>
</head>
<body>
    <my-dashboard></my-dashboard>
</body>
</html>
```

Mustache tokens like `{{i18n.DashboardTitle}}` are automatically resolved from the i18n bundle. You can also use `{{session.username}}` or pass custom data models.

**`js/application.mjs` template:**

```js
import {router} from "/framework/js/router.mjs";
import {session} from "/framework/js/session.mjs";
import {apimanager as apiman} from "/framework/js/apimanager.mjs";
import {securityguard} from "/framework/js/securityguard.mjs";

const init = async _ => {
    window.APP_CONSTANTS = (await import("./constants.mjs")).APP_CONSTANTS;
    window.LOG = (await import("/framework/js/log.mjs")).LOG;
    
    // Set up roles-based security
    securityguard.setPermissionsMap(APP_CONSTANTS.PERMISSIONS_MAP);
    securityguard.setCurrentRole(securityguard.getCurrentRole() || APP_CONSTANTS.GUEST_ROLE);
};

const main = async _ => {
    // Register API keys
    apiman.registerAPIKeys(APP_CONSTANTS.API_KEYS, APP_CONSTANTS.KEY_HEADER);
    
    // Route to the correct starting page
    if (!session.get(APP_CONSTANTS.USERID))
        router.loadPage(APP_CONSTANTS.LOGIN_HTML);
    else
        router.loadPage(APP_CONSTANTS.HOME_HTML);
};

export const application = {init, main};
```

---

## 9. Creating Web Components

Monkshu Web Components are the primary building blocks of your UI. Each component consists of three files:

- `my-component.html` — The Mustache HTML template
- `my-component.mjs` — The component JavaScript module
- `my-component.css` — (Optional) Component styles

**`my-component.html`:**

```html
<style>
    .container { padding: 1rem; border: 1px solid #ccc; }
    .title { font-size: 1.5rem; font-weight: bold; }
</style>

<div class="container">
    <div class="title">{{data.title}}</div>
    <p>{{data.description}}</p>
    <button id="action-btn" onclick="monkshu_env.components['my-component'].handleClick()">
        {{i18n.ClickMe}}
    </button>
</div>
```

**`my-component.mjs`:**

```js
import {router} from "/framework/js/router.mjs";
import {monkshu_component} from "/framework/js/monkshu_component.mjs";
import {apimanager as apiman} from "/framework/js/apimanager.mjs";

// Lifecycle hook: called when the component is connected to the DOM
const elementConnected = async (host) => {
    // Load data for this component instance
    const data = await apiman.rest(APP_CONSTANTS.API_LOAD_DATA, "GET", {}, true);
    my_component.setData(host.id, { title: data.title, description: data.description });
};

// Event handler: called from the HTML template
const handleClick = async () => {
    const host = my_component.element;  // single instance — use my_component.elements[id] for multiple
    const result = await apiman.rest(APP_CONSTANTS.API_ACTION, "POST", {}, true);
    if (result?.result) {
        // Update the component with new data
        await my_component.bindData({ title: "Updated!", description: result.message });
    }
};

// Called when the component is rendered — useful for post-render DOM operations
const elementRendered = async (host, isInitialRender) => {
    if (isInitialRender) {
        const btn = my_component.getShadowRootByHost(host)?.querySelector("#action-btn");
        if (btn) btn.style.backgroundColor = "#007bff";
    }
};

// Register this as a W3C Custom Element
function register() {
    monkshu_component.register(
        "my-component",
        `${APP_CONSTANTS.APP_PATH}/components/my-component/my-component.html`,
        my_component
    );
}

const trueWebComponentMode = true;  // Use Shadow DOM

export const my_component = { trueWebComponentMode, register, elementConnected, elementRendered, handleClick };
```

**Using the component in a page:**

```html
<script type="module">
    import {my_component} from "./components/my-component/my-component.mjs";
    my_component.register();
</script>

<my-component id="comp1"></my-component>
<my-component id="comp2"></my-component>
```

When multiple instances of a component exist on a page, use the `id` attribute to distinguish them. Data and memory are keyed per instance ID.

**Updating a specific component instance:**

```js
// Rebind data for a specific instance
await my_component.bindData({ title: "New Title" }, "comp1");

// Access the shadow root of a specific instance
const shadowRoot = my_component.getShadowRootByHostId("comp2");
const input = shadowRoot.querySelector("#my-input");
```

---

## 10. Calling APIs from the Frontend

The `apimanager` module (`apiman`) handles all API communication from the frontend.

**Basic POST request:**

```js
import {apimanager as apiman} from "/framework/js/apimanager.mjs";

const response = await apiman.rest(APP_CONSTANTS.API_LOGIN, "POST", {
    username: "admin",
    password: "secret"
});

if (response?.result) {
    console.log("Logged in!");
} else {
    console.error("Login failed");
}
```

**POST with JWT token:**

```js
// Send the access token (auto-added from session)
const data = await apiman.rest(APP_CONSTANTS.API_USER_DATA, "POST", {}, true);
```

**Extract JWT from login response:**

```js
// The second `true` tells apimanager to extract and store the JWT from response headers
const loginResp = await apiman.rest(APP_CONSTANTS.API_LOGIN, "POST", credentials, false, true);
```

**GET request:**

```js
const items = await apiman.rest(APP_CONSTANTS.API_LIST_ITEMS, "GET", {category: "books"});
```

**With custom headers:**

```js
const result = await apiman.rest(
    APP_CONSTANTS.API_UPLOAD,
    "POST",
    payload,
    true,           // send token
    false,          // don't extract token
    false,          // no cache
    true,           // don't GZIP
    false,          // don't send error resp
    30000,          // 30 second timeout
    {"X-Custom": "value"}  // custom headers
);
```

**Using the options object form:**

```js
const result = await apiman.rest({
    url: APP_CONSTANTS.API_DATA,
    type: "POST",
    req: { id: 42 },
    sendToken: true,
    timeout: 60000,
    retries: 2
});
```

**Downloading a file:**

```js
await apiman.restBlob(APP_CONSTANTS.API_DOWNLOAD, "report.pdf", "POST", {reportId: "123"}, true);
```

---

## 11. Routing and Navigation

The Monkshu router manages SPA-style navigation without full page reloads.

**Navigate to a page:**

```js
import {router} from "/framework/js/router.mjs";

// Load a page into the current view (no full navigation)
await router.loadPage(APP_CONSTANTS.DASHBOARD_HTML);

// With data models available in the page's Mustache templates
await router.loadPage(APP_CONSTANTS.PROFILE_HTML, { username: "Rohit", role: "admin" });
```

**Navigate (changes window.location):**

```js
// Full browser navigation
router.navigate(APP_CONSTANTS.LOGIN_HTML);
```

**Go back:**

```js
router.back();
```

**Reload current page:**

```js
router.reload();
```

**Check if a URL is in history:**

```js
if (router.isInHistory(window.location.href)) {
    // User was here before in this session
}
```

**Add a page load listener (runs on every page load):**

```js
router.addPageLoadListener(async (url) => {
    // E.g. update analytics or update nav active state
    console.log(`Navigated to: ${url}`);
});
```

---

## 12. Session Management

Monkshu sessions are cookieless — data is stored in `sessionStorage` (tab-isolated, no server cookies). This eliminates CSRF and cookie-hijacking attacks entirely.

**Store a value:**

```js
import {session} from "/framework/js/session.mjs";

session.set("userId", "user_12345");
session.set("userProfile", { name: "Rohit", role: "admin" });
```

**Retrieve a value:**

```js
const userId = session.get("userId");
const profile = session.get("userProfile");
console.log(profile.name); // "Rohit"
```

**Mutate nested objects (auto-persists):**

```js
const profile = session.get("userProfile");
profile.name = "Rohit Kumar";  // Automatically saved back to sessionStorage via Proxy
```

**Check and remove:**

```js
if (session.contains("userId")) {
    session.remove("userId");
}
```

**Destroy on logout:**

```js
session.destroy();  // Clears all session data
router.navigate(APP_CONSTANTS.LOGIN_HTML);
```

---

## 13. Internationalization (i18n)

**Create a language bundle** at `i18n/i18n_en.mjs`:

```js
export const i18n = {
    "AppTitle": "My Enterprise App",
    "LoginButton": "Sign In",
    "WelcomeMessage": "Welcome, {{name}}!",
    "ErrorGeneric": "An error occurred. Please try again."
};
```

**Use in HTML templates** (automatic via the router):

```html
<title>{{i18n.AppTitle}}</title>
<button>{{i18n.LoginButton}}</button>
```

**Use in JavaScript:**

```js
import {i18n} from "/framework/js/i18n.mjs";

// Get a raw string
const title = await i18n.get("AppTitle");

// Get with Mustache rendering
const welcome = await i18n.getRendered("WelcomeMessage", { name: "Rohit" });
// Returns: "Welcome, Rohit!"
```

**Switch language:**

```js
i18n.setSessionLang("fr");
// Now {{i18n.LoginButton}} will load from i18n_fr.mjs
```

Create `i18n/i18n_fr.mjs`:

```js
export const i18n = {
    "AppTitle": "Mon Application Enterprise",
    "LoginButton": "Se connecter",
    "WelcomeMessage": "Bienvenue, {{name}}!"
};
```

---

## 14. Role-Based Access Control

**Define your permission map** in `js/constants.mjs`:

```js
export const APP_CONSTANTS = {
    GUEST_ROLE: "guest",
    USER_ROLE: "user",
    ADMIN_ROLE: "admin",
    
    PERMISSIONS_MAP: {
        guest: [
            "/apps/my-app/login.html",
            "/apps/my-app/register.html"
        ],
        user: [
            "/apps/my-app/dashboard.html",
            "/apps/my-app/profile.html"
        ],
        admin: [
            "/apps/my-app/dashboard.html",
            "/apps/my-app/profile.html",
            "/apps/my-app/admin.html"
        ]
    }
};
```

**Set up security in `application.mjs`:**

```js
import {securityguard} from "/framework/js/securityguard.mjs";

const init = async _ => {
    securityguard.setPermissionsMap(APP_CONSTANTS.PERMISSIONS_MAP);
    securityguard.setCurrentRole(securityguard.getCurrentRole() || APP_CONSTANTS.GUEST_ROLE);
};
```

**After login, set the user's role:**

```js
const loginResp = await apiman.rest(APP_CONSTANTS.API_LOGIN, "POST", creds, false, true);
if (loginResp?.result) {
    securityguard.setCurrentRole(loginResp.role);  // e.g. "user" or "admin"
    router.loadPage(APP_CONSTANTS.DASHBOARD_HTML);
}
```

**Protect components with the `roles` attribute:**

```html
<!-- Only renders if current role has access to this component -->
<admin-panel roles="admin"></admin-panel>

<!-- Multiple roles allowed -->
<user-menu roles="user admin"></user-menu>
```

---

## 15. Server-Sent Events (SSE)

SSE enables the server to push real-time updates to the browser over a persistent HTTP connection. Monkshu has first-class SSE support for both pure-SSE endpoints and long-running API calls.

### Pure SSE Endpoint

**Register in `apiregistry.json`:**

```json
{
    "/apis/live-feed": "apps/my-app/apis/livefeed.js?sse=true&sseint=5000&needsToken=true"
}
```

**Create the SSE API module (`apis/livefeed.js`):**

```js
/**
 * SSE endpoint that pushes live sensor readings every 5 seconds.
 */
exports.doSSE = async (jsonObj, sseEventSender, servObject, headers, url, apiconf) => {
    const reading = await getSensorReading();
    
    sseEventSender({
        event: "sensor-update",  // SSE event type
        id: Date.now(),          // Event ID
        data: reading            // Payload object (JSON-serialised automatically)
    });
};

// Optional: clean up resources when the client disconnects
exports.endSSE = (servObject, headers, url, apiconf) => {
    console.log("Client disconnected from SSE feed");
};
```

**Listen to SSE on the frontend:**

```js
const eventSource = new EventSource("/apis/live-feed?token=" + apiman.getJWTToken());

eventSource.addEventListener("sensor-update", (event) => {
    const data = JSON.parse(event.data);
    console.log("New reading:", data);
    updateChart(data);
});

eventSource.onerror = () => {
    console.error("SSE connection lost");
    eventSource.close();
};
```

### Long-Running API via SSE (`respondviasse`)

For operations that take more than a few seconds (AI inference, report generation, batch processing), configure `respondviasse=true`:

```json
{
    "/apis/generate-report": "apps/my-app/apis/generatereport.js?needsToken=true&respondviasse=true",
    "/apis/get-report-result": "apps/my-app/apis/getreportresult.js?sse=true&needsToken=true"
}
```

The API immediately returns a `{requestid}` and runs asynchronously. The frontend polls via the SSE endpoint for the result.

From the frontend, use the `sseURL` parameter in `apiman.rest`:

```js
const result = await apiman.rest({
    url: APP_CONSTANTS.API_GENERATE_REPORT,
    type: "POST",
    req: { reportType: "quarterly" },
    sendToken: true,
    sseURL: APP_CONSTANTS.API_GET_REPORT_RESULT
});
// `result` resolves when the server pushes the result via SSE
```

---

## 16. Using the Distributed Memory

**Cluster Memory** is shared across all Node.js worker processes on one machine. **Global Distributed Memory** is shared across all servers worldwide.

### Cluster Memory (same machine)

Available everywhere on the backend as `global.CLUSTER_MEMORY`.

```js
// Store data
CLUSTER_MEMORY.set("user_sessions", { user1: "session-abc", user2: "session-xyz" });

// Retrieve data
const sessions = CLUSTER_MEMORY.get("user_sessions");

// Wait for replication across all workers
await CLUSTER_MEMORY.set("config", newConfig, true);  // ensureReplicated=true
```

### Global Distributed Memory (cross-datacenter)

Available as `global.DISTRIBUTED_MEMORY` after `globalmemory.init()` completes.

```js
// Set a value globally (published via Blackboard to all nodes)
DISTRIBUTED_MEMORY.set("active_users_count", 42350);

// Get local snapshot
const count = DISTRIBUTED_MEMORY.get("active_users_count");

// Listen for changes from anywhere in the cluster
DISTRIBUTED_MEMORY.listen("active_users_count", (key, newValue) => {
    console.log(`Active users updated globally: ${newValue}`);
});

// Wait for this node's memory to be in sync before proceeding
if (!DISTRIBUTED_MEMORY.isMemoryInSync()) {
    await new Promise(resolve => DISTRIBUTED_MEMORY.listenMemInSync(resolve));
}
```

Use `CLUSTER_MEMORY` for data that only needs to be shared between workers on the same host. Use `DISTRIBUTED_MEMORY` for data that must be consistent across all servers globally.

---

## 17. Using the Blackboard Event Bus

The Blackboard is a pub/sub event bus that propagates events across the local cluster and to remote replicas. Use it for inter-service communication, cache invalidation, or live notifications.

**Subscribe to a topic:**

```js
const blackboard = require(`${CONSTANTS.LIBDIR}/blackboard.js`);

blackboard.subscribe("user.login", (payload) => {
    LOG.info(`User logged in: ${payload.userId} from ${payload.ip}`);
    updateActiveUserCount();
});
```

**Publish an event:**

```js
// Broadcast to all local and distributed cluster members
await blackboard.publish("user.login", {
    userId: "user_12345",
    ip: "203.0.113.42",
    timestamp: Date.now()
});

// Local cluster only (same machine)
await blackboard.publish("cache.invalidate", {key: "product_list"}, {
    [blackboard.LOCAL_CLUSTER_ONLY]: true
});

// External replicas only (skip local node)
await blackboard.publish("global.sync", data, {
    [blackboard.EXTERNAL_ONLY]: true
});
```

**Unsubscribe:**

```js
const handler = (payload) => { /* ... */ };
blackboard.subscribe("some.topic", handler);
// Later...
blackboard.unsubscribe("some.topic", handler);
```

**Request-Reply pattern:**

```js
const result = await blackboard.requestReply("compute.job", { input: data }, {
    [blackboard.LOCAL_CLUSTER_ONLY]: true
}, 5000 /* 5 second timeout */);
```

---

## 18. Building for Desktop with Electron

Monkshu includes first-class support for building native desktop applications via Electron.

**Build the desktop app:**

```bash
cd build
node buildElectronApp.xf.js
```

The desktop shell is in the `desktop/` directory. Configuration for the Electron app (window dimensions, icons, packaging targets) is in `desktop/conf/`.

The desktop app launches the embedded Monkshu frontend and backend servers, so your web application runs natively without a browser or internet connection. All the same APIs, components, and routing work identically.

---

## 19. Progressive Web App (PWA) Support

**Enable PWA in `application.mjs`:**

```js
import {router} from "/framework/js/router.mjs";

const main = async _ => {
    // Register as a PWA — handles manifest, service worker, and version checks
    await router.setAppAsPWA(10000, APP_CONSTANTS.APP_NAME, {
        name: "My Enterprise App",
        short_name: "MyApp",
        theme_color: "#007bff",
        background_color: "#ffffff",
        icons: [
            { src: "/apps/my-app/img/icon-192.png", sizes: "192x192", type: "image/png" },
            { src: "/apps/my-app/img/icon-512.png", sizes: "512x512", type: "image/png" }
        ]
    });
    
    // Continue with normal app initialisation
    router.loadPage(APP_CONSTANTS.HOME_HTML);
};
```

`setAppAsPWA` automatically generates the web manifest, registers the service worker for offline support, and sets up version-check notifications so users see a prompt when a new version is available.

**Web bundling** (improves PWA load performance):

```bash
cd build
node webbundle.xf.js my-app
```

This bundles all JS modules into a single optimised file. Enable it in `index.html`:

```js
$$.boot(new URL("./", window.location), new URL("./conf", window.location), true);
//                                                                              ^^^^ addwebbundle=true
```

---

## 20. Running in Production

### Cluster Mode

For multi-core production deployments, use the cluster launcher instead of `server.js`:

```bash
# Backend
cd backend/server
node cluster.js

# Frontend
cd frontend/server
node cluster.js
```

Cluster mode spawns one worker per CPU core and uses the Node.js cluster module for zero-downtime restarts of failed workers.

### systemd Service

A ready-to-use systemd unit file is included:

```bash
sudo cp monkshu/monkshu.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable monkshu
sudo systemctl start monkshu
```

Edit `monkshu.service` to set the correct `WorkingDirectory` and `User` for your deployment.

### SSL / TLS

Generate SSL configuration:

```bash
cd build
node genSSLConfig.xf.js
```

For Let's Encrypt:

```bash
./preLetsEncrypt.sh    # Temporarily opens port 80 for ACME challenge
# Run certbot here
./postLetsEncrypt.sh   # Restore configuration and restart
```

For auto-renewal:

```bash
chmod +x certbot.renew.sh
# Add to cron:
0 3 * * * /path/to/monkshu/certbot.renew.sh
```

### Security Hardening

Run the security hardening script after installation:

```bash
./secure.sh
```

This applies file permissions, hardens the OS settings, and configures firewall rules appropriate for production deployment.

### Crash Guard

Monkshu ships with a `crashguard.process.json` for use with PM2:

```bash
npm install -g pm2
pm2 start crashguard.process.json
pm2 save
pm2 startup
```

This ensures the server automatically restarts after crashes.

---

## 21. Troubleshooting

**Server won't start: "Cannot find module"**  
Ensure you're starting the server from the correct directory (`backend/server/` or `frontend/server/`) and that you ran `npm install` in the monkshu root.

**API returns 404**  
Check that your API path in `apiregistry.json` exactly matches the URL you're calling. Verify the file path points to an existing `.js` file. Restart the backend after registry changes (or enable `debug_mode` in `server.json` for hot reload).

**API returns 401/403**  
If `needsToken=true`, ensure the frontend is sending the Bearer token in the `Authorization` header. Check that the token hasn't expired. If using API keys, verify the key value in the registry matches what the frontend is sending.

**Component doesn't render**  
Check the browser console for JavaScript errors. Verify the component name is a valid custom element (must contain a hyphen). Ensure `register()` is called before the HTML tries to use the component. Check if security guard is blocking it due to role restrictions.

**Session data lost on page refresh**  
This is expected behaviour for sensitive data — `sessionStorage` is tab-scoped and survives in-tab navigation. For data that must survive a hard refresh, use `localStorage` or store it server-side.

**SSE connection drops after 30 seconds**  
This is usually a proxy timeout. Configure your reverse proxy (nginx, HAProxy) to allow longer-lived connections for SSE endpoints. In nginx: `proxy_read_timeout 3600s;` for SSE paths.

**Distributed memory not syncing**  
Check that all replica addresses in `blackboard.json` are reachable from all nodes. Ensure firewalls allow the configured port. Check replica node logs for `Global memory sync` messages.

**Debug mode hot reload**  
Set `"debug_mode": true` in `backend/server/conf/server.json` to enable API module reloading on every request. **Never use in production** — it causes significant performance degradation.

---

*Documentation generated from source. Repository: https://github.com/TekMonksGitHub/monkshu*  
*(C) TekMonks. All rights reserved.*
