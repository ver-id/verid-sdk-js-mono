## 0.5.0 (2026-12-21)

### 🚀 Features

- New `onClose` listener: it runs each time the person closes the phone drawer (a tap outside it, Escape, the back gesture), whatever the flow's state. It is not an ending: the flow stays as it was and `open()` shows the drawer again. Use it to restore your page or to offer a button that continues. It also runs after `onComplete`, and never on desktop, where the card is inline. The loader fires it as a `verid:close` DOM event on `host`.

  Issuance flows now end after one attempt: when the person cancels in the app, the request expires or it fails, the card offers no Try again and you hear `onError`. Create a new session to let the person start again. Sharing and authentication flows are unchanged.


### 🩹 Fixes

- Built with tsup 9 and esbuild 0.28. The public API is unchanged.
- Sharing flows now end when the person cancels in their app, or after their app's answer is refused three times: the card offers no Try again and you hear `onError`. After any other failure the card still offers Try again and the flow stays open. The `error` code of a flow that ended is now the reason's name, such as `app_cancel` or `attempts_exceeded`; it stays a code for your logs, not for branching.

### ❤️ Thank You

- kuldeep
- Sten Reijers

## 0.4.1 (2026-11-24)

### 🩹 Fixes

- The component loads Ver.iD's loader only from an https address on Ver.iD's own domain, and throws a TypeError for a sessionContext that names any other.

### ❤️ Thank You

- kuldeep

## 0.4.0 (2026-11-11)

### 🚀 Features

- The SDK is now developed and released from Ver.iD's internal repository, and the GitHub repository is a read-only mirror of it. Package names, npm releases and changelogs stay the same.
- Breaking: `mountVeridEmbeddedComponent` takes `{ container, sessionContext }`, with `sessionContext` exactly as your backend's `createSession` returned it, and the component's lifecycle is now `onReady`, `onComplete`, `onError` and `onCancel`.
  - Each `on*` method returns a function that removes that listener. `onError` passes the error itself, `{ error, error_description? }`, not a `CustomEvent`. A loader that failed to load is reported through `onError` as `loader_unavailable`.
  - The component is no longer an `EventTarget`: `addEventListener` and `removeEventListener` are gone. `host` still fires the `verid:` DOM events for code that listens on the element.
  - Removed export: `VeridEmbeddedEventMap`.

### ❤️ Thank You

- kuldeep

## 0.3.0 (2026-10-30)

### 🚀 Features

- ⚠️  **@ver-id/embedded-browser-client:** mount through Ver.iD's embedded.js loader ([cb77337](https://github.com/ver-id/verid-sdk-js-mono/commit/cb77337))

### ⚠️  Breaking Changes

- **@ver-id/embedded-browser-client:** mount through Ver.iD's embedded.js loader  ([cb77337](https://github.com/ver-id/verid-sdk-js-mono/commit/cb77337))
  mountVeridEmbeddedComponent now drives the loader script at the bootstrap's loaderUri instead of creating the iframe itself. Call component.open() to start the flow; it no longer starts on mount. container must be an HTMLElement (no own <iframe>). The iframe option and component.iframe are gone; component.host is the element the loader renders into. ready fires once the flow has started after open(). Lifecycle arrives as verid: DOM events, re-dispatched as ready/complete/error/cancel; invalid_message errors no longer occur, and loader_unavailable signals that embedded.js could not be loaded. Allow the loaderUri origin in script-src and frame-src. The package no longer depends on @ver-id/core. See the [full migration for this release](https://github.com/ver-id/verid-sdk-js-mono/blob/%40ver-id/embedded-browser-client%400.3.0/UPGRADING.md).

### ❤️ Thank You

- kuldeep