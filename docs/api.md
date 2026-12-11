# Resident API Reference

## Configuration

All configuration uses a struct-and-assign pattern compatible with C++11. `SandboxConfig` is in `ResidentSandboxConfig.h`, pulled in by the `Resident.h` umbrella.

For global instances, use a factory function so construction happens after static init:

```cpp
#include <Resident.h>

Resident::SandboxConfig makeConfig() {
    Resident::SandboxConfig cfg;
    cfg.deviceType = "my-device";
    cfg.extensions = {&myDisplay, &myButton};

    // Courier::Config has a constructor with default args, so designated
    // initializers don't compile under strict ESP-IDF builds. Use direct
    // field assignment.
    Courier::Config courier;
    courier.host = "api.example.com";
    cfg.network  = courier;

    return cfg;
}

Resident::Sandbox sandbox{makeConfig()};

void setup() { sandbox.setup(); }
void loop()  { sandbox.loop(); }
```

### SandboxConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `deviceType` | `const char*` | `nullptr` | Device type string — used for the WiFiManager AP name and the default `/agents/<type>-agent/<deviceId>` WS path |
| `apName` | `const char*` | `nullptr` | The WiFi setup portal's network name, before the id: `"Acme Chrono"` gives `"Acme Chrono 3b21"`. Null or empty is `"Resident <DeviceType>"`. Kept to the 32 bytes a network name allows (see [WiFi setup portal](#wifi-setup-portal)) |
| `firmwareVersion` | `const char*` | `nullptr` | The board build's version string, announced in the device hello (see [Hello](#hello)). Omitted from the hello when null. |
| `profileRef` | `const char*` | `nullptr` | Name+version of this device type's out-of-band authoring document (e.g. `"m5stick@2"`), announced in the device hello. Omitted when null. |
| `extensions` | `Extensions` | `{}` | Drivers and extensions registered with the sandbox (registration order is preserved across `begin()` / `registerModule()` / `update()` / `onAppReset()`) |
| `telemetry` | `TelemetryCallback` | `nullptr` | Called with outgoing telemetry JSON strings (also settable later via `sandbox.setTelemetryCallback`) |
| `timezone` | `const char*` | `nullptr` | IANA timezone string applied at construction (e.g. `"Europe/London"`); also settable later via `sandbox.setTimezone` |
| `systemDisplay` | `SystemDisplay*` | `nullptr` | Optional text display; Resident's internal handler calls `displayText()` automatically on connection state changes |
| `systemLED` | `SystemLED*` | `nullptr` | Optional LED indicator; Resident's internal handler calls `solidColor()` automatically on connection state changes |
| `network` | `std::optional<Courier::Config>` | unset | Networking opt-in. Set ⇒ Sandbox constructs an internal `Courier::Client`, drives WiFi / transports, fires connection callbacks. Unset ⇒ standalone runtime, no WiFi pulled in. |
| `persistApps` | `bool` | `true` | Save the last successfully-loaded app to flash and restore it on boot. Set to `false` to disable for a build. |
| `gateTickOnConnection` | `bool` | `false` | Pause `on_tick` and event dispatch while disconnected. The default is offline-first: the app keeps running; only network sends wait. |
| `openUnsafeLibs` | `bool` | `false` | Give the app environment the full Lua stdlib. The default removes `os`/`io`/`package`/`require`/`load`/`dofile`/`loadstring`/`loadfile`/`debug` and `string.dump`. Setting it gives apps `load` with its default mode, which loads binary chunks: only for builds whose apps are trusted. Either way, `setmetatable`, `getmetatable` and `collectgarbage` are the narrowed versions in `src/ResidentAppBaseLib.h`: no `__gc` metatables, no userdata metatables, no lasting collector changes. |
| `freshAppEnvironment` | `bool` | `true` | Reset app globals to the runtime baseline on every `loadApp` — nothing from the previous app survives except the store slot. Set `false` for builds whose apps need globals to persist across loads. |
| `executionDeadlineMs` | `uint32_t` | `1000` | Per-dispatch **wall-clock** hard deadline, in milliseconds (init / one tick / one event / one chunk / each framework hook). No Lua hook is installed at dispatch start; a one-shot timer installs a stopping hook once the deadline passes. Over-deadline aborts the dispatch with a `runtime_error` (`execution deadline exceeded (N ms)`); the app survives, and the hook keeps raising until the dispatch returns, in every coroutine. The third abort inside 30 s suspends the app (`app_throttled`). Available on every platform; `0` = no hard guard. |
| `executionSoftDeadlineMs` | `uint32_t` | `0` | Per-dispatch **wall-clock** soft deadline, in milliseconds. A dispatch that outlives it is reported — a rate-limited `[WARN]` line (`log.warn`'s) plus a `slow_dispatch` telemetry event — and allowed to finish. Measured at disarm, so it also covers time spent inside a blocking C binding, where no Lua hook fires. Independent of `executionDeadlineMs` and available on every platform; `0` = no reporting. |
| `luaArenaRegions` | `uint8_t` | `8` | How many 256 KB regions of PSRAM the Lua heap's small-object arena may hold (`ResidentSlabAlloc.h`). Blocks of up to 512 bytes come from it, with no lock and no per-object header; larger ones, and everything past the cap, from the system allocator. A region is taken when needed and returned when it empties. `0` = no arena. Ignored on an ESP32 without PSRAM, which never has one. |
| `fastTrig` | `bool` | `true` | On an ESP32, `math.sin`/`math.cos` reduce an argument between 200 and 2^20 in magnitude themselves (`ResidentFastTrig.h`), where newlib is about twenty times slower than for a small one. Within 2 ulp of the true value, so not always newlib's float. `false` = newlib's results bit for bit. No effect on a host build. |
| `framework` | `std::optional<FrameworkConfig>` | unset | Embed a framework module: `{name, version, source}` — privileged Lua the sandbox hosts outside the app (see [Framework modules](#framework-modules)). |
| `systemButton` | `Resident::SystemButton*` | `nullptr` | Optional button the runtime polls to skip the boot countdown (and, via `onSystemButtonHold`, a runtime hold gesture). Held through boot, it opens the WiFi setup portal (`wifiPortalHoldMs`). Implement `Resident::SystemButton` and pass a pointer here. |
| `wifiPortalHoldMs` | `unsigned long` | `3000` | Holding the `systemButton` through boot this long opens the WiFi setup portal, keeping the saved network (see [WiFi setup portal](#wifi-setup-portal)). `0` turns it off |
| `systemMic` | `Resident::SystemMic*` | `nullptr` | Optional microphone the runtime streams via the mic pump (see [SystemMic](#residentsystemmic)). On M5 boards use the shipped `Resident::M5Mic` (`#include <ResidentM5Mic.h>`); otherwise implement `Resident::SystemMic`. Not a `Driver` — the pump owns its `begin()`/`end()`. |
| `persistentStore` | `Resident::PersistentStore*` | `nullptr` | Override the backing store for persistence. `nullptr` uses NVS on device; inject a fake in tests. |
| `appCrashLimit` | `uint8_t` | `3` | Consecutive crashes after which a running app is quarantined (see [App quarantine](#app-quarantine)). `0` disables the quarantine. |
| `appCleanMs` | `uint32_t` | `600000` | How long an app must run without a crash for its crash count to be cleared (10 minutes). |
| `statusDisplay` | `SystemDisplay*` | `nullptr` | **Deprecated** — use `systemDisplay`. Kept as a fallback; a compile-time warning nudges migration. |
| `statusLED` | `SystemLED*` | `nullptr` | **Deprecated** — use `systemLED`. Kept as a fallback; a compile-time warning nudges migration. |

The `extensions` field is filled with a brace-list of `Extension*` pointers in registration order:

```cpp
cfg.extensions = {&displayDriver, &buttonDriver, &imuDriver};
```

The `network` field uses field assignment to avoid designated-initializer pitfalls:

```cpp
Courier::Config courier;
courier.host = "resident.inanimate.tech";
courier.port = 443;
cfg.network  = courier;
```

Omit `cfg.network` entirely to run standalone. `sandbox.hasNetwork()` reflects this choice; `sandbox.courier()` and `sandbox.ws()` assert if called on a no-network sandbox (programming error, not a recoverable runtime state).

---

## Resident::Sandbox

The single public Resident class. The Lua sandbox composed with optional [Courier](https://github.com/inanimate-tech/courier) connectivity.

Include with:

```cpp
#include <Resident.h>
```

### Construction

```cpp
Resident::SandboxConfig cfg;
// ... populate fields ...
Resident::Sandbox sandbox{cfg};
```

`Sandbox` is move-non-trivial (it holds Lua state, optional Courier, callback closures) — declare it as a global / static, not a stack local in `setup()`.

If `cfg.network` is set, the internal `Courier::Client` is constructed inside the `Sandbox` constructor and is available via `sandbox.courier()` immediately. Transports are not yet wired up — that happens in `setup()`.

### Lifecycle

```cpp
sandbox.setup();   // call from Arduino setup() (after peripheral init)
sandbox.loop();    // call from Arduino loop()
```

`setup()` is idempotent: a second call is a no-op.

### Lifecycle ordering

1. **Constructor** — applies the config. If `cfg.network` is set, the internal `Courier::Client` is constructed (but not started). If `cfg.timezone` is set, it is applied. If `cfg.telemetry` is set, it is stored.
2. **`setup()`** — in order:
   1. The user-registered `onConfigureNetwork(cb)` fires (if any), receiving the `Courier::Client&`. Use this to configure transports, register additional transports, or set TLS certificates.
   2. Resident's internal Courier hooks are wired (status-display / status-LED updates, reserved-type message routing).
   3. WiFiManager AP name is set to `"<apName> <id-suffix>"`, by default `"Resident <DeviceType> <id-suffix>"` (see [WiFi setup portal](#wifi-setup-portal)). It overwrites a `c.setAPName(...)` made in `onConfigureNetwork`: set `SandboxConfig::apName` instead.
   4. The sandbox initialises: Lua state is created, then Resident builds a de-duplicated lifecycle list of all managed objects — the `extensions[]` entries plus any role-slot peripherals (`systemDisplay`, `systemLED`, `systemButton`). Each object in that list receives `begin()` and `registerModule()` exactly once (idempotent), in registration order. Globals are registered.
   5. `Courier::Client::setup()` runs, which kicks WiFi and transports. During this:
      - `onCourierConnectionChange` fires for each state transition (`WifiConnecting` → `WifiConnected` → `NetworkReady` → `TransportsConnecting` → `Connected`, etc.). Internal handler updates `systemDisplay`/`systemLED`, then the user's `onConnectionChange(cb)` callback fires.
      - `onCourierNetworkReady` fires on every entry to `NetworkReady` (WiFi up, time sync attempted, no persistent transport running). The user's `onNetworkReady(cb)` callback runs; the state machine moves on when it returns.
      - `onCourierTransportsWillConnect` fires once before transports begin. Internal handler sets the default `/agents/<type>-agent/<id>` WS path, then the user's `onTransportsWillConnect(cb)` callback fires (override the path here).
      - `onCourierConnected` fires when fully connected. The user's `onConnected(cb)` callback runs.
3. **`loop()`** — in order:
   1. `Courier::Client::loop()` drives the network state machine and reads transports.
   2. **Driver heartbeat:** the de-duplicated lifecycle list is walked once and `update()` is called on each object. Role peripherals (`systemDisplay`, `systemLED`, `systemButton`) update every loop regardless of app state or connectivity. All other extensions update only while an app is loaded (running or suspended). Connectivity does not gate either cadence.
   3. If a persisted app is waiting to load, the boot countdown runs (and the function returns early).
   4. The Lua `on_tick(ctx, dt_ms)` callback fires at 10 FPS (100 ms interval) while an app is Running. Connectivity does not gate it unless `SandboxConfig::gateTickOnConnection` is set.
   5. Up to one pending event is delivered to `on_event(ctx, event)`.

### Setup-phase callbacks (register before `setup()`)

```cpp
sandbox.onConfigureNetwork([](Courier::Client& c) {
    c.transport<Courier::WebSocketTransport>("ws").onConfigure([](auto& t) {
        t.setRootCA(rootCertPem);
    });
});
```

| Callback | Signature | Fires |
|----------|-----------|-------|
| `onConfigureNetwork` | `void(Courier::Client&)` | Once at the top of `setup()`, before any Courier wiring. Use to configure existing transports (TLS certs, custom WiFi callbacks via `c.onConfigureWiFi(...)`) or to register additional transports (`c.addTransport<MqttTransport>(...)`). |

### Reactive callbacks (single-slot — last registration wins)

Register before or after `setup()`. Each call replaces the previous handler for that slot.

```cpp
sandbox.onTransportsWillConnect([]() {
    // Override the default WS endpoint:
    String path = String("/devices/") + sandbox.getDeviceId();
    sandbox.ws().setEndpoint("resident.inanimate.tech", 443, path.c_str());
});

// Legacy un-channelled path only — see Channel routing below for new code.
sandbox.onMessage([](const char* transport, const char* type, JsonDocument& doc) {
    if (strcmp(type, "config") == 0) {
        // handle a custom message type
    }
});

sandbox.onConnectionChange([](Courier::State state) {
    // fires on every state transition; systemDisplay/systemLED are already updated
});

sandbox.onConnected([]() {
    // fires when fully connected — good place to load a bootstrap app
    static bool loaded = false;
    if (loaded) return;
    loaded = true;
    sandbox.loadApp(bootstrapLua);
});
```

### Message interposition

Three tools for platform wrappers that need to sit in front of the sandbox's message routing without re-implementing it. Their reach differs: `onMessageFilter` is **legacy un-channelled path only**; `deferAppLoads` and `injectMessage` apply across both the legacy path and channel routing (see [Channel routing](#channel-routing)).

```cpp
// Pre-routing filter (single-slot), legacy un-channelled path only (no
// "channel" field). Runs before app-load deferral, reserved-type routing
// (app/app_event/forget), and the user onMessage callback. Return
// true to continue routing; false to consume the message. Channelled
// messages never reach this filter.
sandbox.onMessageFilter([](const char* transport, const char* type, JsonDocument& doc) {
    if (strcmp(type, "my_platform_thing") == 0) { handleIt(doc); return false; }
    if (isDuplicate(doc["nonce"] | "")) return false;
    return true;
});

// Defer app loads during a memory/CPU-sensitive window (e.g. voice
// recording — a Lua compile would stall the audio path). Applies to app
// loads on the legacy path AND the "system" channel (handleSystemMessage
// checks the same defer flag). Stash is last-one-wins; clearing applies it
// immediately. Other message types flow normally. The applied stash routes
// straight to loading — the filter already ran at receipt (legacy path only),
// so a dedup filter like the one above won't drop it a second time.
sandbox.deferAppLoads(true);
// ... later ...
sandbox.deferAppLoads(false);          // applies any stashed app now
sandbox.hasDeferredAppLoad();          // pending stash?

// Route a message through the sandbox's full receive pipeline exactly as if
// it arrived from a transport — channel-aware: a "channel" field in doc sends
// it through handleAppMessage/handleSystemMessage/onMessageWithChannel same
// as a real transport message; no "channel" field takes the legacy path
// (filter → deferral → reserved-type routing → onMessage). For wrappers with
// their own receive path, and for native tests.
sandbox.injectMessage("mqtt", "app", doc);
```

| Callback | Signature | Fires |
|----------|-----------|-------|
| `onNetworkReady` | `void()` | On every entry to `Courier::State::NetworkReady`, including each reconnect cycle: WiFi is up and time sync has been attempted, no persistent transport is running. Blocking: runs inside `loop()`, so app ticks, overlays and extension updates are paused until it returns; must not call `loop()`. |
| `onTransportsWillConnect` | `void()` | Once, after Resident sets the default WS path and before transports start. Override the path here. |
| `onMessage` | `void(const char* transport, const char* type, JsonDocument&)` | **Legacy un-channelled path only** — fires for messages with no `channel` field, and only for non-reserved types (reserved types `app`/`app_event`/`forget` are still routed internally on that path, no super-call needed). Channelled messages (`channel:"app"`/`"system"`/custom) never reach this callback — see [Channel routing](#channel-routing). |
| `onConnectionChange` | `void(Courier::State)` | On every state transition. Resident's internal handler updates `systemDisplay`/`systemLED` first; your callback runs alongside (does not replace). |
| `onConnected` | `void()` | When fully connected. Often used to load a bootstrap app — guard with a function-local `static bool loaded` to avoid re-firing on reconnect. |

### Channel routing

Incoming messages carry an envelope `channel` field that steers them onto one of three planes. This is the routing new senders should use; the un-channelled path above is legacy.

```json
{ "channel": "app",    "type": "turn", "data": { "n": 1 } }
{ "channel": "system", "type": "ota", "url": "..." }
{ "channel": "metrics", "type": "sample", "value": 42 }
```

| `channel` value | Routes to | Notes |
|-----------------|-----------|-------|
| `"app"` | `handleAppMessage` → Lua `on_event(ctx, event)` with `event.name = type` | Data plane. No reserved types here — `type:"forget"` on this channel is just an event, not a persistence op. Self-echo (`from == getDeviceId()`) and duplicate `nonce` (16-entry ring, exact match) are dropped before delivery. Gated like `sendAppEvent`: dropped when no app is loaded or the app defines no `on_event`. The legacy `app_event` envelope (`{"type":"app_event","name":...,"data":...}`) is still accepted here for one release, logging `[deprecated] app_event wrapper; send channel:"app" with type=<event name>` — until a [host hello](#hello) arrives, after which it is dropped and counted. |
| `"runtime"` | `handleRuntimeMessage` → the same queue as `"app"`, with `event.channel == "runtime"` | The framework plane: the device's own host talking to a [framework module](#framework-modules), which trusts it as such. Same checks as `"app"` (self-echo, the shared nonce ring, the size cap, the gate). Courier's default transport is the sandbox's own host connection, so a frame there that states `channel:"runtime"` is routed here. |
| `"system"` | `handleSystemMessage` | Control plane. Reserved types are handled internally: `app` (with `deferAppLoads` and the `description` display below), [`chunk`](#sandbox-controls), `forget`, [`framework`](#framework-modules), [`hello`](#hello), `goodbye`. Any other type falls through to the single `"system"` slot registered via `onMessageWithChannel("system", cb)`. |
| anything else | the matching slot registered via `onMessageWithChannel(name, cb)` | Single slot per channel name (exact string match), last registration wins. An unregistered channel is logged (`Resident::Sandbox: no handler for channel '<channel>' (type '<type>'); dropped`) and the message is dropped. Up to 8 slots (`onMessageWithChannel` does not include `"app"` — the data plane belongs to the Lua app, not a C++ slot). |
| *(absent)* | the legacy un-channelled path | Logs `[deprecated] un-channelled '<type>' message; sender should stamp channel`, then `onMessageFilter` → deferral → reserved-type routing → `onMessage`. Closed once a [host hello](#hello) arrives: dropped and counted instead. |

**The plane comes from the ingress, not the frame.** `handleAppMessage` always delivers `event.channel == "app"` and never reads the frame's own `channel` field; `handleRuntimeMessage` always delivers `"runtime"`. A wrapper with its own receive path decides the plane by which one it calls: an ingress any peer can write (a LAN multicast group, a broadcast topic every device publishes to) calls `handleAppMessage`, so a frame that stamps `channel:"runtime"` or `"driver"` there is delivered as an ordinary `app` event; only an ingress that only the device's own host can write calls `handleRuntimeMessage`.

```cpp
// Public entry points, callable directly by wrappers with their own receive
// path (e.g. per-transport/topic hooks) — no loopback through Courier needed.
sandbox.handleAppMessage(transportName, type, doc);      // peers: always "app"
sandbox.handleRuntimeMessage(transportName, type, doc);  // own host only: "runtime"
sandbox.handleSystemMessage(transportName, type, doc);

// Register a "system" (or custom) channel slot.
sandbox.onMessageWithChannel("system", [](const char* transport, const char* type, JsonDocument& doc) {
    if (strcmp(type, "ota") == 0) { /* ... */ }
});
```

**Control-plane emit** — `sandbox.sendSystem(doc)` stamps `doc["channel"] = "system"` and sends it via the default transport (`courier().send`). For device control messages (voice start/end, etc.). Returns `false` when no network is configured or the send fails; the doc is stamped either way, so a caller inspecting it afterward always sees the envelope.

**Data-plane emit** — `sandbox.publishEvent(name, dataJson)` builds `{channel:"app", type:name, data, from:getDeviceId(), src:"device", seq, nonce, ts_ms}` and hands it to the event sink. `seq` is the device's per-sender monotonic sequence (uint32, per-boot, one counter for all frames sent via this path; the `nonce` suffix reuses the same count). It goes to: the sink set via `setEventSink(EventSink)` if one is registered, otherwise `courier().send` on the default transport. Rate-limited with a token bucket (5 events/s sustained, burst of 10). It never raises: `publishEvent` returns `false` only when the event will never go (no sink/network, send failure, oversize payload, or a name that is empty, longer than 31 bytes or holds a control character); a rate-limited or offline send is queued and returns `true`. `publishEventEx(name, dataJson, keep = false, channel = "app")` returns the underlying `SendResult::{Sent, Queued, Dropped}`. This is the shared implementation behind `events.send` (see [Lua API](#events-module)) and any C++ caller.

```cpp
using EventSink = std::function<bool(JsonDocument&)>;
sandbox.setEventSink([](JsonDocument& doc) {
    return myTransport.publish(doc);   // return true on success
});
```

**Description-on-load display** — when an `app` load message (on either the legacy path or the `"system"` channel) carries a `description` field, it's shown on `systemDisplay` via `displayText()` at receipt (before any `deferAppLoads` stash is applied — a deferred load's description was already shown at receipt, so the deferred-apply path shows nothing). On by default; call `sandbox.setShowDescriptions(false)` to disable — e.g. on devices whose `systemDisplay` *is* the main app screen.

### Sandbox controls

```cpp
sandbox.loadApp(luaCode);              // compile and run a Lua source string
sandbox.loadChunk(luaChunk);           // run a chunk in the RUNNING app's state (surgical update)
sandbox.sendAppEvent(name, dataJson[, channel]); // queue an event to the running app (default channel "driver")
sandbox.onMessageWithChannel(name, cb); // register a channel slot (see Channel routing)
sandbox.sendSystem(doc);               // stamp channel:"system", send via default transport
sandbox.publishEvent(name, dataJson);  // stamp channel:"app" event, rate-limited/queued, send via sink
sandbox.publishEventEx(name, dataJson, keep, channel); // same, returning SendResult
sandbox.setEventSink(fn);              // override publishEvent's/events.send's destination
sandbox.setSystemSink(fn);             // override sendSystem's destination (hello + telemetry included)
sandbox.requestHello();                // re-queue the device hello
sandbox.hostHelloSeen();               // true once a host hello arrived this boot
sandbox.setShowDescriptions(show);     // toggle description → systemDisplay on app load
sandbox.setTimezone("Europe/London");  // IANA zone — performs UDP lookup on first use
sandbox.hasTimezone();                 // true after a successful setTimezone call
sandbox.isAppRunning();                // true when an app is compiled and active
sandbox.suspendApp();                  // pause the running app's tick without unloading it
sandbox.resumeApp();                   // resume a suspended app
sandbox.isAppSuspended();              // true between suspendApp() and resumeApp()
sandbox.onSystemButtonHold(cb);        // cb(true) on hold (past threshold), cb(false) on release
sandbox.addOverlay(&ov, &surface, prio); // register a claim on a display surface, with priority
sandbox.requestOverlay(&ov, show);       // request show/hide; per-surface arbitration picks winners
sandbox.removeOverlay(&ov);              // deregister (tears the overlay down, resumes app if it suspended)
sandbox.startCapture(stream, format);  // {system, capture} bracket + mic stream
sandbox.endCapture();                  // stop the stream, close the bracket
sandbox.startMicStream();              // stream systemMic frames, no brackets (board owns control frames)
sandbox.stopMicStream();               // stop streaming
sandbox.isMicStreaming();              // true while streaming
sandbox.setMicStreamSink(fn);          // override the binary frame sink
sandbox.generationId();                // const String& — ID of the last loaded app
sandbox.setTelemetryCallback(cb);      // wire telemetry JSON to your transport
sandbox.clearPersistedApp();           // wipe the saved app from the persistent store (and any quarantine)
sandbox.isAppQuarantined();            // true while a crashing app is held back
```

`loadApp` stops any running app, calls `onAppReset()` on all extensions, generates a new `generationId`, and compiles the new app. An app must define at least one of `init`, `on_tick`, or `on_event` — compilation is rejected otherwise.

`loadChunk(code)` runs a Lua chunk **in the running app's `lua_State`** — an in-place patch, where `loadApp` is a restart. Globals, queued events and timing survive, and `init()` is **not** re-called, so a chunk that reassigns a function or a table entry swaps it without costing the app its state. Wire entry: `channel:"system", type:"chunk", code:"..."`.

- If the chunk (re)defines `init`/`on_tick`/`on_event`, the cached dispatch refs are refreshed and the redefinition takes effect on the next dispatch.
- Success emits `chunk_applied` telemetry; a compile or runtime error emits `chunk_error` (Serial too) and leaves the app running. A chunk is not a transaction — statements before a runtime error did run.
- Returns `false` on compile error, runtime error, no app loaded, or during a `deferAppLoads` window. Deferred chunks are **dropped** with a log, never stashed.
- Never persisted. NVS keeps the base app; senders re-send chunks after a reboot.

`suspendApp` pauses the Lua tick (`on_tick` and event dispatch) without unloading the app — Courier and extension `update()` keep running. While suspended, every declared extension receives `onAppRunning(false)` so the status display is freed for direct text (e.g. a "Listening" overlay via `SystemDisplay::displayText()`); `resumeApp` reverses this with `onAppRunning(true)`. Both are no-ops when no app is loaded, and repeated calls don't re-notify. `isAppRunning()` stays `true` while suspended — suspension is a separate axis queried via `isAppSuspended()`. Events arriving while suspended are queued, not dropped (though a long suspend can overflow the 8-slot ring, losing the oldest), and `loadApp` always clears suspension.

`onSystemButtonHold(cb)` turns the `systemButton` role slot into a runtime hold gesture: `cb(true)` fires once when the button is held past the threshold (~500 ms), `cb(false)` on release. It is inert only during the boot countdown (where a hold forgets the persisted app), so it also fires in `Ready` with no app loaded. Combined with an [Overlay](#residentoverlay) and the [SystemMic](#residentsystemmic) streaming pump it composes into push-to-talk with no per-device boilerplate — see the `m5stick-voice` example.

`addOverlay` / `requestOverlay` / `removeOverlay` and `startMicStream` / `stopMicStream` / `isMicStreaming` / `setMicStreamSink` are covered under [Resident::Overlay](#residentoverlay) and [Resident::SystemMic](#residentsystemmic).

`setTimezone` is a no-op on `nullptr` or empty input. Success means ezTime resolved the zone (either from its own cache or via one UDP lookup to `timezoned.rop.nl`); failure logs and leaves `hasTimezone() == false`. Affects local time in the Lua [`datetime` module](#datetime-module) (and the deprecated `time.localtime()`, `time.mktime()`, `time.strftime()`); until it succeeds, local time is UTC.

### Identity and state accessors

```cpp
sandbox.getDeviceId();    // const String& — device ID; virtual: events' from, nonce prefix and self-echo use it (default: chip MAC-derived)
sandbox.getDeviceType();  // const char* — from SandboxConfig::deviceType
sandbox.isConnected();    // true when Courier reports State::Connected
sandbox.isTimeSynced();   // true after NTP/HTTP time sync
sandbox.hasNetwork();     // true iff cfg.network was set at construction
sandbox.courier();        // Courier::Client& — asserts if !hasNetwork()
sandbox.ws();             // Courier::WebSocketTransport& — asserts if !hasNetwork()
sandbox.enterNetworkReady(); // tear down transports, re-enter NetworkReady; false if !hasNetwork() or Courier refuses
```

`courier()` and `ws()` are not nullable accessors — they assert. The pattern is *"if you wrote code that calls these, you also chose to set `cfg.network`"* — the static configuration choice should be obvious from the call site. Guard with `hasNetwork()` only in library code that intends to support both modes.

### Standalone mode

Omit `cfg.network` to run with no networking pulled in:

```cpp
Resident::SandboxConfig cfg;
cfg.extensions = {&myLED};
Resident::Sandbox sandbox{cfg};

void setup() {
    sandbox.setup();
    sandbox.loadApp(
        "function on_tick(ctx, dt_ms)\n"
        "  local t = ctx.time_ms / 1000\n"
        "  led.set_rgb(math.sin(t)*127+128, 0, 0)\n"
        "end\n"
    );
}

void loop() { sandbox.loop(); }
```

In standalone mode:

- `hasNetwork()` returns `false`; `courier()` and `ws()` assert.
- `isConnected()` always returns `false`.
- `enterNetworkReady()` returns `false`.
- `onConfigureNetwork` / `onNetworkReady` / `onTransportsWillConnect` / `onMessage` / `onConnectionChange` / `onConnected` never fire — but registering them is harmless.

---

## WiFi setup portal

A networked sandbox with no saved network (or one it can't reach) opens Courier's setup portal: an open access point serving WiFiManager's pages, where someone picks the network the device should join. Everything about it is set from the sandbox's config and from Courier.

**The network's name** is `"<apName> <id>"`, `<id>` being the first four hex digits of the chip-derived device id. Set `SandboxConfig::apName`; null or empty gives `"Resident <DeviceType> <id>"`. A WiFi network name is at most 32 bytes, so a long `apName` is shortened, never the id. The identity screen's "Configure WiFi" line shows the same name. Resident sets the name during `setup()`, after `onConfigureNetwork`, so `c.setAPName(...)` there is overwritten: use the config field.

```cpp
cfg.deviceType = "chrono";
cfg.apName     = "Acme Chrono";      // the portal: "Acme Chrono 3b21"
```

**Holding the system button through boot opens the portal** with the saved network kept, so a device can be moved to another network. `setup()` checks the `systemButton` just before it starts Courier; while the button is down it shows "Keep holding / for WiFi setup" on the `systemDisplay` and waits, and once it has been held for `SandboxConfig::wifiPortalHoldMs` (3 s by default) it calls Courier's `openConfigPortal()` and carries on. A release before then boots as usual. Powering the device off and on leaves the portal and joins the saved network. The press starts no runtime hold (`onSystemButtonHold`) until the button is released, so a push-to-talk wired to the same button does not start as the portal opens. `wifiPortalHoldMs = 0` turns the gesture off; it needs a `systemButton` and a network.

**The pages' title, menu and look** are WiFiManager settings, reached through Courier's `onConfigureWiFi`, which runs once before WiFiManager first connects or serves the portal:

```cpp
sandbox.onConfigureNetwork([](Courier::Client& c) {
  c.onConfigureWiFi([](WiFiManager& wm) {
    wm.setTitle("Acme");
    wm.setCustomHeadElement("<style>button{background:#0a7}</style>");
  });
});
```

Resident leaves `onConfigureWiFi` to the application: it registers nothing there, so your callback is the only one.

**The portal serves only WiFi setup.** Courier closes WiFiManager's firmware-upload, erase and restart pages, which would otherwise be open to anyone who joins the access point; `Courier::Config::portalMaintenancePages = true` (on `cfg.network`) restores them. See Courier's docs/api.md, "The config portal's maintenance pages".

**The pages' words** (button labels, the saved message) are compile-time strings in WiFiManager, changed with a strings file named by `WM_STRINGS_FILE`: Courier's docs/api.md, "The portal's words", has the build flags and an example.

## Resident::Extension

The base class for all sandbox extensions. Extend it directly when you only need to register a Lua module — no hardware events required.

Include with:

```cpp
#include <ResidentExtension.h>   // or <Resident.h>
```

### Virtual interface

| Method | Default | Description |
|--------|---------|-------------|
| `name() const` | *(pure virtual)* | Module name as registered in Lua (e.g. `"imu"`) |
| `registerModule(LuaModule& m)` | no-op | Populate the Lua module table using the builder |
| `begin()` | no-op | Hardware / module init — called once by `Sandbox::setup()` |
| `update()` | no-op | Per-loop tick at full main-loop rate (not Lua's 10 FPS) |
| `onAppReset()` | no-op | Called before each new app is compiled |
| `onAppRunning(bool running)` | no-op | Called when an app starts or resumes (`true`), and when it stops or is suspended (`false`) |
| `runsWithoutApp() const` | `false` | `update()` runs every loop for the system roles and, for any other extension, only while an app is loaded. Answer `true` to be updated with no app too, for work of the firmware's own (`LvglModule` does once a [system layer](#the-system-layer) is in use) |

### Idempotent early init

```cpp
Resident::Extension::beginExtension(myExtension);
```

Call this before `sandbox.setup()` to run `begin()` early (e.g. a status display that must be ready before the sandbox). `Sandbox::setup()` calls `beginExtension` on every extension; the second call is a no-op.

---

## Resident::Driver

Extends `Extension` with a hardware-event surface. Use `Driver` when your extension needs to fire events into the Lua `on_event` callback or react to app start/stop.

Include with:

```cpp
#include <ResidentDriver.h>
```

### Added interface

| Method | Default | Description |
|--------|---------|-------------|
| `sendEvent(name, fields, count)` (protected) | — | Push a driver-generated event into Lua |

All `Extension` methods (`name`, `registerModule`, `begin`, `update`, `onAppReset`, `onAppRunning`) are inherited unchanged. `onAppRunning` lived here until 0.8.6; it is on `Extension` now, because the extension that most needs it — a graphics module — registers no hardware.

### `sendEvent` (protected)

```cpp
void sendEvent(const char* name, const EventField* fields, int fieldCount);
```

Queues a driver event into the sandbox event ring. The event appears in Lua as `on_event(ctx, event)` with the fields as the `event.data` table — the same shape wire events use.

```cpp
// In a button driver's ISR or debounce handler:
EventField fields[] = {
    { "id",    EventField::INT,    { .i = buttonId } },
    { "state", EventField::STRING, { .s = "pressed" } },
    { "mag",   EventField::FLOAT,  { .f = 1.5f } },
    { "held",  EventField::BOOL,   { .b = true } },
};
sendEvent("button", fields, 4);
```

### EventField struct

```cpp
struct EventField {
    const char* key;
    enum Type { INT, STRING, FLOAT, BOOL } type;
    union {
        int         i;
        const char* s;
        float       f;
        bool        b;
    };
};
```

| Field | Description |
|-------|-------------|
| `key` | Field name — appears as `event.data.<key>` in Lua |
| `type` | `EventField::INT`, `STRING`, `FLOAT`, or `BOOL` |
| `i` / `s` / `f` / `b` | The value, in the union member matching `type` |

### Inheritance ordering rule

When a Driver also implements another interface (e.g. `SystemDisplay`), `Driver` must be the **leftmost** base class:

```cpp
// OK — Driver (and therefore Extension) is leftmost
class MyDriver : public Resident::Driver, public Resident::SystemDisplay { ... };

// BROKEN — SystemDisplay is leftmost; the LuaModule trampoline cast will be wrong
class MyDriver : public Resident::SystemDisplay, public Resident::Driver { ... };
```

This matters because `LuaModule::method<>` casts the stored `Extension*` pointer directly to the `Class*` type. The cast is valid only when `Extension` is the leftmost base — i.e. when `static_cast<Class*>(extensionPtr)` produces the same address. See [Resident::LuaModule](#residentluamodule) for details.

### When to use Extension vs Driver

- Use `Extension` when you only register a Lua module (read sensors, control outputs from Lua, but no driver-generated events).
- Use `Driver` when your extension needs to push events into Lua (`sendEvent`). App start/stop (`onAppRunning`) reaches every declared extension, Driver or not.

### Driver lifecycle and update cadence

Every object Resident manages — sandbox extensions and the device-role
peripherals (system display, system button, system LED, system mic) — is a `Driver`
(hence an `Extension`). `begin()` runs once for each at setup. `update()`
runs on a single de-duplicated list every loop:

- **Role peripherals** (whatever you assign to `config.systemDisplay` /
  `systemLED` / `systemButton`) update **every loop, always** — so
  the status screen and system button work before any app exists and across a
  brief reconnect.
- **Other extensions** update **only while an app is loaded** (running or
  suspended).
- **Connectivity gates neither** `update()`, nor the Lua `on_tick` (unless
  `SandboxConfig::gateTickOnConnection` is set).

A driver fills a device role by implementing the role interface (`SystemDisplay`
/ `SystemButton` / `SystemLED`, each a `Driver` subclass) — that's the
*capability*. (`SystemMic` is a role slot too, but not a `Driver`: it is a
[standalone capture interface](#residentsystemmic) whose lifecycle belongs to
the mic pump, not the extension set.) `SystemDisplay` additionally has an optional `restoreContent()`
(default no-op): repaint the surface's underlying content after the last
[Overlay](#residentoverlay) claiming it releases. Whether it's *used* in that role is the per-device config slot,
so the same driver is reusable across boards. An object fills at most one role.
(`StatusDisplay` / `StatusLED` remain as deprecated aliases for `SystemDisplay`
/ `SystemLED`.)

Driver events (`sendEvent`) are delivered to the app only while an app is
loaded; emitted with no app loaded, they are dropped.

---

## Resident::LuaModule

A builder that populates a Lua module table from C++ member functions, static functions, and constants. You receive a `LuaModule&` in your `registerModule` override — you do not construct one yourself.

Include with:

```cpp
#include <ResidentLuaModule.h>
```

### Member functions

```cpp
void registerModule(Resident::LuaModule& m) override {
    m.method<IMUDriver, &IMUDriver::accel>("accel")
     .method<IMUDriver, &IMUDriver::gyro>("gyro");
}
```

For const member functions:

```cpp
m.method<DisplayDriver, &DisplayDriver::width>("width")   // int width(lua_State*) const
```

The template requires two explicit parameters — the class type and the member function pointer. This is C++14-compatible; no extra compiler flags are needed.

### Static functions

```cpp
m.staticMethod("now_ms", [](lua_State* L) -> int {
    lua_pushinteger(L, millis());
    return 1;
});
```

`staticMethod` accepts any `lua_CFunction` (`int(*)(lua_State*)`).

### Fallthrough

```cpp
m.fallthrough(&MyModule::l_index);   // any lua_CFunction, receives (table, key)
```

Gives the module table a metatable whose `__index` is the supplied function — for extensions whose global must resolve missing keys against a table owned elsewhere. `ResidentLvglModule` uses this to keep luavgl's constants and constructors reachable alongside `lvgl.bind`.

### Constants

```cpp
m.constant("VERSION", 1)
 .constant("SCALE",   0.01)
 .constant("LABEL",   "imu")
 .constant("ENABLED", true);
```

Overloads accept `int`, `double`, `const char*`, and `bool`.

### The state

```cpp
lua_State* L = m.state();
```

The state the module table is being built in, for an extension that must hand it to a C library's own registration API. Do not keep it: the sandbox owns the state's lifetime, and it lives for the sandbox's lifetime (`registerModule` runs once, at setup).

### The leftmost-base rule

`method<C, &C::fn>` stores your `Extension*` and casts it to `C*` at call time using `static_cast`. This is only correct when `Extension` is the leftmost base of `C` (so the pointer addresses are equal). Satisfy this by listing `Driver` (or `Extension`) first in any multi-inheritance class declaration. See [Inheritance ordering rule](#inheritance-ordering-rule) in the Driver section.

---

## Resident::Extensions

A fixed-capacity list of `Extension*` pointers passed to `SandboxConfig`.

```cpp
cfg.extensions = {&display, &button, &imu};
```

| Constant | Value | Description |
|----------|-------|-------------|
| `Extensions::MAX` | `16` | Maximum number of extensions per sandbox |

Extensions are stored in registration order. `begin()`, `registerModule()`, `update()`, and `onAppReset()` are all called in registration order.

The user owns the extension instances (typically global or static variables). The `Extensions` struct holds raw pointers and does not manage lifetime.

---

## Resident::RenderTargets

The render-target registry — the single place a board's drawable surfaces are declared, and the seam between "the panel, addressable" (the board's job) and the machinery a graphics library needs to draw on it (the module's job). It is INTERNAL machinery: the graphics modules resolve `bind(name)` against it and arbitrate ownership through it. It is deliberately NOT broadcast: surface geometry is an authoring fact, and the one authority for authoring facts is the document behind the hello's `profile` key. A static-capacity table (`RenderTargets::MAX` = 8), no allocation, board-lifetime (entries survive app loads; `clear()` exists for tests).

A board registers **one library-agnostic target per panel**:

```cpp
#include <ResidentRenderTargets.h>   // also pulled in by Resident.h

class MyPanel : public Resident::PanelTarget {
  int32_t width() const override  { return M5.Display.width(); }
  int32_t height() const override { return M5.Display.height(); }
  void blit(int32_t x, int32_t y, int32_t w, int32_t h,
            const uint16_t* px) override {
    M5.Display.startWrite();
    M5.Display.setAddrWindow(x, y, w, h);
    M5.Display.writePixels(px, (int32_t)w * h);
    M5.Display.endWrite();
  }
};
MyPanel myPanel;
Resident::RenderTargets::addPanel("main", &myPanel, "rect");
```

`PanelTarget` is the whole board-side surface: geometry plus a synchronous RGB565 blit. **Byte order: big-endian (high byte first)** — the SPI wire order, which is also LovyanGFX's internal 16-bit sprite format (`swap565`); a caller holding little-endian pixels (LVGL's native RGB565) swaps before calling, as `LvglModule`'s flush does.

#### Lending a frame

A panel that already holds every pixel it shows can lend that memory to the renderer instead of being handed copies of it:

```cpp
class MyPanel : public Resident::PanelTarget {
  // ... width(), height(), blit() as above; blit() must write into _store too
  bool frame(Frame& out) override {
    if (!_store) return false;          // no memory for one: blit() is used
    out.px = _store;                    // width() x height(), RGB565 in the
    out.stride = width();               // MCU's NATIVE order (what LVGL draws)
    return true;
  }
  void presentFrame(int32_t x, int32_t y, int32_t w, int32_t h) override {
    // put _store's rectangle on the glass, swapping bytes on the way out
  }
};
```

`LvglModule` then creates the display in `LV_DISPLAY_RENDER_MODE_DIRECT`: each changed area is rendered once, straight into the frame, and `presentFrame()` is told the rectangle. Through `blit()` the same pixel is written to a draw buffer, swapped there, read back and written into the panel's store, and an area taller than the draw buffer is rendered in bands, each a walk of the widget tree. The rules: the frame stays where it is for the panel's life; `stride` must equal `width()`; `blit()` keeps working and lands in the same frame, so the frame is always what the glass shows; a `DisplayOptions::buffer` supplied by the board takes precedence over a lent frame. The default `frame()` returns false. `RESIDENT_PANEL_FRAME` is defined by a Resident that has this.

The modules then build their own machinery over that one target when Lua binds it — `LgfxModule` allocates and owns a full-frame sprite and presents it with a single blit; `LvglModule` creates and owns the `lv_display_t`, its partial draw buffers and the flush callback over the same blit.

| Member | Description |
|--------|-------------|
| `addPanel(name, panel, shape = "rect")` | The board's registration: attach a `PanelTarget` and take geometry from it. Same name merges. Returns `false` when full or `panel` is null. |
| `add(name, w, h, shape, module)` | Declare a module bit on a target (what the modules call from `addDisplay`). Same name merges: geometry and shape refresh, module bit ORed in. `shape` `nullptr` keeps the existing/default. |
| `panel(name)` | The registered `PanelTarget*`, or null. |
| `claim(name, module)` | **Bind is the claim.** Set the owner (last claim wins). `false` for unknown names. |
| `owner(name)` / `isOwner(name, module)` | The owner bit (`0` = unowned); `isOwner` is the present-path gate and is strict — an UNOWNED target answers `false` for everyone. |
| `release(module)` | Release every target this module owns (called from each module's `onAppReset`); returns the count. |
| `releaseAll()` | Release everything, whoever owns it. |
| `count()` / `entry(i)` | Iterate the entries (`{name, w, h, shape, modules, owner, panel}`). |
| `clear()` | Tests only — surfaces are hardware, not app state. |

Names and shapes are stored as pointers; the registrant keeps them alive (string literals in firmware).

#### Bind is the claim (ownership)

Two graphics libraries cannot both drive one panel: a full-frame sprite push and LVGL's partial flushes overwrite each other and the glass strobes. So the registry holds **one owner bit per target**, and `lgfx.bind(name)` / `lvgl.bind(name)` are both the app's library DECLARATION and its ownership CLAIM:

- **Last bind wins**, either module, in either direction.
- The **non-owner's present path stands down silently**: an `lgfx` `flip()` is dropped, and LVGL's flush callback returns without touching the panel (its display refresh timer is paused too, so it doesn't even render). Drawing keeps working — only presenting is gated.
- **On takeover** the incoming owner repaints everything it can (`LvglModule` invalidates the whole active screen), because the pixels on the glass were the other library's a moment ago.
- **`onAppReset` releases every claim** (each module releases its own), so each app's first bind is a clean claim. This is also what kills the app-reset blank-frame race: the wipe of the outgoing LVGL tree invalidates a blank screen, but an unowned display never flushes it behind the incoming app.

Out of this arbitration by design: the **system/status display role** and **overlays**. Those write through the board's own path (the driver that owns the status text and its sprite), so connection text and overlays reach the glass whether or not an app has claimed the panel.

---

## Resident::DisplayDriver

```cpp
#include <ResidentDisplayDriver.h>   // also pulled in by Resident.h
```

A driver that owns glass. It declares its screens, and listing it in `SandboxConfig::extensions` is all a board does: the sandbox registers every screen at `initialize()`, drawing libraries find them by name, and Lua reaches their settings through [`screens`](#screens-module).

```cpp
class KeysDisplay : public Resident::DisplayDriver {
public:
  const char* name() const override { return "keys"; }
  int screenCount() const override { return 3; }
  Resident::Screen screen(int i) const override {
    Resident::Screen s;
    s.name = kNames[i];          // "key1", "key2", "key3"
    s.target = &_panels[i];      // a PanelTarget: geometry + blit
    s.dpi = 213;
    s.group = 1;                 // one backlight rail behind all three
    return s;
  }
  bool setScreen(int i, const char* key, lua_State* L, int idx) override {
    if (strcmp(key, "brightness") != 0) return false;   // -> screens.set raises
    setBacklight(luaL_checknumber(L, idx));
    return true;
  }
  void getScreen(int i, lua_State* L) override {
    lua_pushnumber(L, _level); lua_setfield(L, -2, "brightness");
  }
  void onAppReset() override { setBacklight(kDefault); }   // every app starts here
};
```

| `Screen` field | Meaning |
|---|---|
| `name` | the name apps use: `lvgl.bind(name)`, `screens.get(name)` |
| `target` | the `PanelTarget` (geometry, blit, `frameDone`) |
| `shape` | `"rect"` or `"round"` |
| `depth` | 16 colour, 8 greys, 1 one-bit |
| `dpi`, `bufferRows` | sizing hints for a drawing library (0 = its default) |
| `group` | screens sharing a knob share a nonzero group |
| `scheme` | `"dark"` (light marks on a dark ground: glass that emits — TFT, AMOLED, LED, VFD) or `"light"` (dark marks on a light ground: e-paper, a reflective STN). A physical fact, not a colour: a framework picks its colours for the scheme, as CSS does for `color-scheme`. Default `"dark"`; anything but `"light"` is `"dark"` |

Settings arrive one key at a time, in no set order, through `setScreen`; `commitScreen(i, L)` then runs once per `screens.set` call, so a driver whose settings constrain each other (a one-bit screen's `black` below its `white`) stages them and validates together, raising with `luaL_error`.

`screen(i)` must be safe at static init: it states facts and pointers and measures nothing (geometry is read from the target when needed). One driver may own several screens. `restoreContent()` repaints what the driver shows when nothing else owns its glass (its status text, a last frame); the overlay arbiter calls it when a `SystemDisplay`'s last claim releases, and `LvglModule` when a [system layer](#the-system-layer) empties over a screen no app has bound. Every `SystemDisplay` is a `DisplayDriver` with no screens by default, so a status-only display declares none and a dual-role one (status text and the app's glass) overrides `screenCount()`/`screen()`.

## Resident::SystemDisplay

Interface for connection-state text output. Implement it in a display driver and pass a pointer via `SandboxConfig::systemDisplay`. (Renamed from `StatusDisplay`, which remains as a deprecated plain alias — existing subclasses compile unchanged, but `SandboxConfig::statusDisplay` itself is deprecated in favor of `systemDisplay`.)

```cpp
class MyDisplay : public Resident::SystemDisplay {
public:
    void begin() override { /* init display hardware */ }
    void update() override { /* optional per-loop update */ }
    void displayText(const char* text) override {
        display.print(text);
    }
};
```

| Method | Default | Description |
|--------|---------|-------------|
| `displayText(const char* text)` | *(pure virtual)* | Show a status string — called by Resident's internal handler on connection state changes |
| `begin()` | no-op | Called once during `Sandbox::setup()` |
| `update()` | no-op | Called every `Sandbox::loop()` |

A Driver can implement `SystemDisplay` as a second interface for dual-use hardware (display + driver). Follow the [inheritance ordering rule](#inheritance-ordering-rule) — `Driver` must come first.

---

## Resident::SystemLED

Interface for a simple LED indicator driven by connection state. (Renamed from `StatusLED`, which remains as a deprecated plain alias — existing subclasses compile unchanged, but `SandboxConfig::statusLED` itself is deprecated in favor of `systemLED`.)

```cpp
class MyLED : public Resident::SystemLED {
public:
    void solidColor(uint32_t color) override {
        neopixel.setPixelColor(0, color);
        neopixel.show();
    }
};
```

| Method | Default | Description |
|--------|---------|-------------|
| `solidColor(uint32_t color)` | *(pure virtual)* | Set the LED to a packed `0xRRGGBB` color — called by Resident's internal handler on connection state changes |

Resident's internal handler calls `solidColor` automatically as the connection state changes (yellow during WiFi setup, cyan while transports connect, green when connected, orange while reconnecting, red on failure). `SystemLED` is a `Driver` subclass and therefore inherits the standard `Driver` lifecycle: `begin()` is called once during `Sandbox::setup()` and `update()` is called every loop (both default to no-ops). Override `begin()` to initialize LED hardware there rather than in the constructor.

---

## Resident::SystemMic

A capture source the runtime can stream: 16-bit signed mono PCM, with `sampleRate()` the single source of truth for the wire format. Assign one via `SandboxConfig::systemMic`.

Unlike the other role slots, **`SystemMic` is not a `Driver`** — it has no Lua surface, no events, no per-loop `update()`. It is a standalone interface whose lifecycle belongs to the **mic pump**: capture runs between `begin()` and `end()`, and the pump calls those in `startMicStream()` / `stopMicStream()`, so capture hardware (a shared codec, a background task) is held only while streaming. Any Lua-facing mic activity — levels, meters — is a separate extension's concern, fed by your board's own plumbing.

### Using an M5 device? The driver is already written

Resident ships `Resident::M5Mic` (any board M5Unified's mic supports: M5StickS3, M5StickC Plus2, M5Stack ...). It is opt-in — one include, one object, nothing else to get right:

```cpp
#include <ResidentM5Mic.h>       // not pulled in by Resident.h

Resident::M5Mic micDriver;
cfg.systemMic = &micDriver;
```

M5Unified must be in *your* project's `lib_deps` (it already is if you build for an M5 board); Resident itself does not depend on it. Internally `M5Mic` handles the awkward parts of M5Unified's asynchronous mic — buffer-completion tracking, keeping the capture queue primed, mic-task priority — and exposes `audit()` health counters if you want to check pipeline integrity in the field. See `src/ResidentM5Mic.h` for the full story; it is also the worked reference for writing your own adaptor.

### The interface

```cpp
class MyMic : public Resident::SystemMic {
public:
    bool begin() override { return startCapture(); }  // acquire hw; pipeline runs from here on
    void end() override { stopCapture(); }            // release hw (e.g. shared codec)
    int read(int16_t* buf, int maxSamples, int timeoutMs) override {
        // Copy out of a buffer *we* own; return what was actually ready.
        return drainCaptured(buf, maxSamples, timeoutMs);
    }
    uint32_t sampleRate() const override { return 16000; }
};
```

| Method | Default | Description |
|--------|---------|-------------|
| `begin()` | *(pure virtual)* | Acquire the capture hardware and start the pipeline; `false` = failed. Re-`begin()` while capturing must be benign |
| `end()` | no-op | Stop capture and release the hardware, e.g. for the speaker side of a shared full-duplex codec |
| `read(int16_t* buf, int maxSamples, int timeoutMs)` | *(pure virtual)* | Drain up to `maxSamples` 16-bit mono samples; return the count actually written (0 if none ready) |
| `sampleRate()` | *(pure virtual)* | Capture rate in Hz (e.g. `16000`) |
| `frameSamples()` | `512` | Natural read chunk size (the pump's per-loop read size, capped at 512) |

The **streaming pump** ships its frames over the WebSocket:

```cpp
bool ok = sandbox.startMicStream();  // mic->begin(), then each loop(): drain + send raw int16 frames
sandbox.stopMicStream();             // mic->end() — capture hardware released
sandbox.isMicStreaming();            // true while streaming
sandbox.setMicStreamSink(fn);        // bool(const uint8_t* data, size_t len) — default: ws().sendBinary
```

`startMicStream()` returns `false` (and does not start streaming) when no `systemMic` is configured or its `begin()` fails. While streaming, each `Sandbox::loop()` reads up to `frameSamples()` (capped at an internal 512-sample buffer) and forwards the bytes to the sink — the default sink is `ws().sendBinary`. The pump adds **no framing or control frames**. Streaming is independent of app state — it continues while the app is suspended.

### Capture brackets

`startCapture` / `endCapture` wrap the same pump in control-plane frames, so the metadata rides the bracket and the media payloads stay raw:

```cpp
sandbox.startCapture();            // stream = 1, format = 1 by default
sandbox.endCapture();
```

```json
{ "channel": "system", "type": "capture", "data": { "state": "start", "stream": 1, "format": 1 } }
{ "channel": "system", "type": "capture", "data": { "state": "end",   "stream": 1 } }
```

The start bracket is sent before the first media frame; if it fails to send, capture does not start. A failed `startMicStream()` closes the bracket it opened and `startCapture` returns `false`. `startCapture` on an already-streaming sandbox returns `true` without re-bracketing. Boards that own their own control frames use `startMicStream` / `stopMicStream` directly instead.

### Writing a mic adaptor

Capture backends are usually asynchronous — DMA or a background task filling buffers while your code runs — and that makes drivers easy to get subtly wrong. Every rule below has silently corrupted audio in a real driver:

1. **Capture runs from `begin()` to `end()`; `read()` only drains.** Keep the pipeline running and its buffers queued from `begin()` onwards; `read()` copies out what already landed. Don't start a capture inside `read()` and wait for that one buffer — a pipeline that holds a destination only while `read()` is in flight loses everything in between. Backends commonly discard the partial chunk they were holding whenever their queue runs dry, with no error and no counter, and every gap is an audible splice.
2. **Never give capture hardware the caller's `buf`.** Record into memory the driver owns and copy out. An async backend keeps writing its destination after the call that queued it returned — so passing `buf` straight through is a background write into memory the caller already considers its own.
3. **`timeoutMs == 0` means do not block.** Return what is ready this instant, `0` if that's nothing. The pump calls `read(buf, frameSamples(), 0)` from `Sandbox::loop()`, so blocking there stalls the whole sandbox — app ticks, transports, overlays and all. `timeoutMs > 0` is a ceiling to respect, not a duration to fill; never block unbounded.
4. **Short reads are legal.** The return value is authoritative — never assume `maxSamples` were written. Returning `0` is routine and just means nothing has been captured yet.
5. **Assume a single caller.** `read()` is called by exactly one reader — the pump, or one producer task — so drivers need no locking against concurrent reads.

Backend-specific extras (health counters, per-channel metrics, one-shot capture) belong on your concrete driver type, reached by the board code that owns the instance — not on `SystemMic`. `src/ResidentM5Mic.h` is the worked reference over an asynchronous backend, including how it derives buffer completion without polling.

---

## Resident::Overlay

An overlay is a transient **claim on a display surface** — a "Listening" prompt, a recording animation — shown on top of, or instead of, whatever the surface normally displays.

```cpp
class ListeningOverlay : public Resident::Overlay {
public:
    void onAcquire() override { display.displayText("Listening"); }
    // onDraw(dt) / onRelease() are optional too (default no-op)
};
```

| Method | Default | Description |
|--------|---------|-------------|
| `onAcquire()` | no-op | You now own the surface; paint the first frame here for immediate response |
| `onDraw(dtMs)` | no-op | Animation heartbeat while owning, paced on the app-tick cadence (~10 FPS) — the overlay takes over the suspended app's tick slot. Event-driven repaints outside `onDraw` are fine too |
| `onRelease()` | no-op | You no longer own the surface — wind down internal state only; the arbiter handles app resume and surface restore |

Register and drive overlays from the Sandbox:

```cpp
sandbox.addOverlay(&overlay, &systemDisplay, 100);  // claim on a surface, with priority
sandbox.requestOverlay(&overlay, true);             // request show; false to hide
sandbox.removeOverlay(&overlay);                    // deregister
```

**Arbitration is per surface.** Overlays bound to the same surface contend by priority (highest wins; ties go to the earlier registration); overlays on different surfaces are independent and can all show at once. A `nullptr` surface means a **dedicated surface**: the overlay contends with nothing, never suspends the app, and no restore is issued for it — right for a display that exists only to show this overlay.

**App suspension is derived, not declared:** the app is suspended while any winning claim's surface is *dual-role* — the same display is both an app-facing extension (in `cfg.extensions[]`) **and** a `system*` role slot. On such a shared surface the app must be stopped from drawing over the overlay, so the arbiter calls `suspendApp()` while the claim is held and `resumeApp()` when it ends. An app pushed while a dual-role claim is held loads suspended rather than ticking beneath the overlay. The arbiter only resumes an app it suspended itself — a device-initiated `suspendApp()` survives overlay churn.

**Surface restore belongs to the surface.** When a surface's last claim releases, the arbiter calls `SystemDisplay::restoreContent()` on it — repaint the underlying content (last app frame, idle screen, prior status text) there. Overlays never restore; a handoff to another overlay on the same surface issues no restore.

Core ships the overlay *mechanism* and no concrete overlays; the running app is not overlaid by any of Resident's own status screens (those show only when no app owns the display).

---

## Lua API

Apps run inside the sandbox Lua state. The sandbox provides built-in globals and modules; drivers add their own globals via `registerModule`.

### App callbacks

At least one of these globals must be defined in the loaded Lua source. If none are found, the app is rejected.

```lua
function init(ctx)
    -- called once after compilation; use for one-time setup
end

function on_tick(ctx, dt_ms)
    -- called at 10 FPS; dt_ms is elapsed ms since the last tick
end

function on_event(ctx, event)
    -- called for each queued event (driver events and app_events)
end
```

All callbacks receive a `ctx` table. `on_tick` also receives `dt_ms` (integer, milliseconds). `on_event` also receives an `event` table.

### `ctx` table

| Field | Type | Description |
|-------|------|-------------|
| `time_ms` | integer | Milliseconds since the current app was loaded |
| `generation_id` | string? | The `generationId` the server stamped on the app load message — `nil` when the load didn't carry one (direct C++ loads, NVS restores) |

The table is IDENTICAL in every callback. The wall clock is not on `ctx`: read it from the [`datetime` module](#datetime-module) (`datetime.now()`).

### `event` table

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Event name (e.g. `"button"`, `"my_event"`) |
| `from` | string | Source identifier — empty string for driver events |
| `ts_ms` | integer | Timestamp in milliseconds (`millis()`) when the event was queued |
| `channel` | string | Source discriminator, always present: `"app"` or `"runtime"` for wire-borne frames, as decided by the entry point the frame arrived through (`handleAppMessage` or `handleRuntimeMessage`), never by the frame's own `channel` field; `"driver"` for hardware/driver events and host-firmware `sendAppEvent` injections (unless the caller passed a channel) |
| `src` | string? | The frame's `src` envelope field (e.g. `"server"`), only when present on the frame; `nil` for internal events |
| `seq` | integer? | The frame's per-sender monotonic `seq`, only when present on the frame; `nil` for internal events |
| `data` | table | The payload, for EVERY event — driver and wire alike, one shape. Parsed by one set of rules: strings (unescaped), integers, floats, booleans, and nested objects/arrays to 3 container levels (deeper containers are skipped with their key; JSON `null` leaves a hole at its array index). Unparseable or oversized (> `RESIDENT_EVENT_JSON_MAX`) data drops the whole event rather than delivering it garbled |
| *(deprecated shadow)* | scalar | DRIVER events also mirror their top-level scalars onto the event table (`event.index`). Envelope keys win over a colliding field. Read `event.data.*`; the shadow goes with the next major |

```lua
function on_event(ctx, event)
    if event.name == "button" then
        log.info("button " .. tostring(event.data.id))
    elseif event.name == "update" then
        log.info("color: " .. event.data.color)
    end
end
```

### `log` module

Writes to the device serial port. `log.error` also emits a `log_error` telemetry event.

| Function | Description |
|----------|-------------|
| `log.info(msg)` | Print info message |
| `log.warn(msg)` | Print warning message |
| `log.error(msg)` | Print error message and emit telemetry |

```lua
log.info("hello from Lua")
log.error("something went wrong")
```

### `events` module

Publishes an event on the app data plane (`channel:"app"`) — the Lua-side entry point to [`Sandbox::publishEvent`](#channel-routing), which every recipient (this device's own network peers, or a server relay) delivers back as `on_event(ctx, event)` with `event.name` set to the published name.

| Function | Returns | Description |
|----------|---------|-------------|
| `events.send(name)` | `"sent"` \| `"queued"` \| `"dropped"` | Publish `name` with no data |
| `events.send(name, data)` | same | Publish `name` with a table of string/number/boolean/table values as `event.data` |
| `events.send(name, data, opts)` | same | `opts.keep = true` marks a message queue-overflow eviction never removes |

Both success states are truthy, so a caller that only needs "will this go?" can treat the result as a boolean.

`name` is 1–31 bytes of UTF-8 with no control characters (`RESIDENT_EVENT_NAME_MAX`, announced in the hello as `limits.eventNameBytes`). A receiver holds an event's name in a 32-byte buffer, so it drops an incoming event with a longer name rather than deliver it cut short. Any other characters are fine, `:` included (`"view:main"`). A name outside the rule is not sent: the call returns `"dropped"` and the reason goes to `log.warn`'s line.

```lua
events.send("turn")
events.send("color_change", { hue = 180, label = "warm" })
events.send("state", { on = true, pos = { x = 1, y = 2 }, tags = { "a", "b" } })
events.send("escalation", { level = 3 }, { keep = true })
```

`data` serializes to a JSON object. String keys and values are JSON-escaped (`"`, `\`, `\b`, `\f`, `\n`, `\r`, `\t`). Any other control character, and any byte that does not start a well-formed UTF-8 sequence, goes out as U+FFFD, so every frame is valid RFC 8259 JSON however many times it is parsed and serialized on the way. The substitution is lossy: send binary data encoded (hex, base64), not raw. A number that is NaN or infinite has no JSON form and is skipped with its key (inside an array it becomes `null`). Values may be strings, numbers, booleans, or tables nested up to 3 table levels (counting `data` itself): a string-keyed table becomes a JSON object; a table with a non-empty array part (`#t > 0`) becomes a JSON array of elements `1..#t` (don't mix array and string keys — string keys of an array-part table are ignored). Top-level integer keys, deeper tables, and other value types (functions, userdata) are silently skipped per-key; unsupported array *elements* serialize as `null` to hold their position.

Serialized into a bounded buffer of `RESIDENT_EVENT_JSON_MAX` bytes (default 1024; override with a build flag, e.g. `-DRESIDENT_EVENT_JSON_MAX=2048`). An oversized payload is never truncated — the event is dropped and a line is logged to Serial.

**Delivery.** Sends over the rate limit (shared token bucket: 5 events/s sustained, burst of 10) or while offline QUEUE into a bounded outbound queue (`RESIDENT_EVENT_QUEUE_SIZE`, default 16) and drain in order from `loop()` as tokens and connectivity allow. Envelopes are stamped (`seq`/`nonce`) at enqueue, so ordering holds and retries are dedup-safe. Overflow eviction prefers the oldest non-keeper and feeds the drop counter. `"dropped"` means the event will never go: empty name, oversize payload, or evicted while the queue was full of keepers.

### `lgfx` module (optional)

Idiomatic LovyanGFX drawing from Lua — present only when the firmware registers displays into an `LgfxModule` and lists it in `SandboxConfig::extensions`:

```cpp
#include <ResidentLgfxModule.h>
M5Canvas canvas{&M5.Display};                          // the frame buffer object
Resident::LgfxSpriteTarget<M5Canvas> lgfxMain{&canvas};
Resident::LgfxModule lgfxModule;
// setup: Resident::RenderTargets::addPanel("main", &myPanel);
//        lgfxModule.addDisplay("main", &lgfxMain);
//        cfg.extensions = {..., &lgfxModule};
```

Both adapters are duck-typed templates — instantiate with anything carrying LovyanGFX's drawing API (`LGFX_Device`, `LGFX_Sprite`, `M5Canvas`, `M5GFX`, a test fake). With `LgfxSpriteTarget<T>` the MODULE owns the frame buffer: on the first bind it calls `setColorDepth(16)` + `createSprite(...)` at the registered panel's geometry (idempotent — a board that pre-created the sprite for its own status path keeps the one buffer), and `flip()` blits it through the panel. `LgfxLovyanTarget<T>` is for targets that present themselves: construct it with a presenter callback, or with none for direct-to-panel targets where drawing is already live. Colors are 24-bit `0xRRGGBB` everywhere; LovyanGFX converts to the panel/sprite depth (it interprets `uint32_t` colors as RGB888).

```lua
local g = lgfx.bind("main")      -- raises a Lua error for unknown names
g:fillScreen(0x000000)
g:fillCircle(80, 60, 20, 0xFF5533)
g:setTextColor(0xFFFFFF); g:setTextSize(2); g:setCursor(4, 4); g:print("hi")
g:drawString("centered", g:width() // 2, 30)
g:flip()                         -- present to the glass
```

Handle methods (colon-call), matching LovyanGFX names/argument orders: `fillScreen(c)` · `drawPixel(x,y,c)` · `drawLine(x0,y0,x1,y1,c)` · `drawRect/fillRect(x,y,w,h,c)` · `drawRoundRect/fillRoundRect(x,y,w,h,r,c)` · `drawCircle/fillCircle(x,y,r,c)` · `drawTriangle/fillTriangle(x0,y0,x1,y1,x2,y2,c)` · `setTextColor(fg[,bg])` · `setTextSize(s)` · `setTextDatum(d)` (constants on the module table: `lgfx.TL_DATUM`, `TC`, `TR`, `ML`, `MC`, `MR`, `BL`, `BC`, `BR`, `L_BASELINE`, `C_BASELINE`, `R_BASELINE`) · `setCursor(x,y)` · `print(text)` · `drawString(text,x,y)` · `width()` · `height()` · `flip()`.

**Present semantics:** `g:flip()` presents the frame — one blit of the module-owned sprite through the target's registered [`PanelTarget`](#residentrendertargets), or (for a target with no readable buffer) the presenter callback the firmware supplied, or nothing at all for direct-to-panel targets where drawing is live. Deliberately small this pass: default font + size multiplier only — no font selection, images, or Lua-created sprites.

**`lgfx.bind(name)` is also the ownership claim** ([bind is the claim](#bind-is-the-claim-ownership)): it allocates the frame buffer if needed and takes the target. While another module owns it — because the app called `lvgl.bind` on the same target, or because an app reset released every claim — `g:flip()` is **dropped silently**; drawing calls still work. `addDisplay(name, target, shape = "rect")` declares the `MODULE_LGFX` bit on the target in the [`RenderTargets`](#residentrendertargets) registry.

### `lvgl` module (optional)

Retained-mode UI from Lua — LVGL 9 through the [Inanimate luavgl fork](https://github.com/inanimate-tech/luavgl)'s display-scoped binding. Present only when the firmware names registered panel targets in an `LvglModule` and lists it in `SandboxConfig::extensions`. Opt-in like the lgfx module, with an extra requirement: the board's own build must supply LVGL and luavgl (`lib_deps`). There is **no glue driver to write**: the module owns `lv_init`, the `millis` tick source, the `lv_display_t` over the board's [`PanelTarget`](#residentrendertargets), its draw buffers, the flush callback, the `lv_timer_handler` pump and the app-reset tree wipe. See `examples/m5stick-demo`'s `m5stick-lvgl` env for the full wiring.

```cpp
#include <ResidentLvglModule.h>   // not pulled in by Resident.h
Resident::LvglModule lvglModule;
// setup, after the board registered its panel:
Resident::RenderTargets::addPanel("main", &myPanel);
Resident::LvglModule::DisplayOptions opts;
opts.dpi = 240;                                 // 0 = LVGL's default
opts.bufferRows = 14;                           // 0 = auto: the whole panel if that is
                                                // at most 64 KB, else height/10 (min 8)
lvglModule.addDisplay("main", opts);            // or addDisplay("main")
// cfg.extensions = {..., &lvglModule};
```

`DisplayOptions` also takes a board-supplied draw buffer (`buffer` + `bufferBytes`, e.g. `heap_caps_malloc(..., MALLOC_CAP_INTERNAL | MALLOC_CAP_DMA)`); leave it null and the module allocates with `lv_malloc`: with `bufferRows` at 0, a buffer for the whole panel when that is at most 64 KB (`kWholePanelBytes`), so a small glass is drawn in one pass, falling back to height/10 rows if LVGL's heap cannot give it. The `lv_display_t` is created **on the first bind** — or when firmware first asks for its [system layer](#the-system-layer) — so a board whose apps never use LVGL and whose firmware draws on no system layer allocates no display and no buffers. `LV_COLOR_DEPTH` must be 16 (the blit contract is RGB565); the flush byte-swaps LVGL's little-endian pixels into the panel's wire order.

```lua
local h = lvgl.bind("main")    -- raises a Lua error for unknown names
h.Label { text = "hi", align = lvgl.ALIGN.CENTER }
h:set_theme { screen = { bg_color = "#0b0b10" } }
```

`lvgl.bind(name)` returns luavgl's display-scoped handle (idempotent per display): widget constructors parented to that display's active screen, `screen()`/`clean()`/`HOR_RES()`/`VER_RES()`/`mirror()`/`set_default()`/`set_theme{...}`, everything else falling through to the full luavgl module — see the fork's `docs/display-bind.md` for the handle contract and `prompts/lvgl.md` for the app-author surface. The `lvgl` global is Resident's module table (just `bind`), with a metatable falling through to luavgl's own module table — so `lvgl.Font`, `lvgl.ALIGN`, `lvgl.Anim` etc. resolve normally once the module has loaded, which happens on the first `bind` call. Two things follow: fallthrough keys are `nil` before any `bind` (bind first — apps always do), and Resident's name-based `bind` shadows luavgl's userdata-based `lvgl.bind(disp)` (use `lvgl.disp` functions if you truly need the raw form).

**Fonts.** luavgl resolves `lvgl.Font(name, size, weight)` against the families compiled into `lv_conf.h` first; anything else — including a built-in family compiled out — goes to the resolver a board installs with `lvglModule.setFontResolver(fn)` (`const lv_font_t* fn(const char* family, int size, int weight)`, return `nullptr` for a family you don't carry, and luavgl tries the next name in a comma list). `lvgl.SYMBOL.<NAME>` is LVGL's `LV_SYMBOL_*` set as Lua strings (`lvgl.SYMBOL.PLAY`, `OK`, `CLOSE`, `BELL`, `WIFI`, `BATTERY_FULL` …); the glyphs render only from a font that carries LVGL's icon range, as every built-in and a board's own fonts may.

**Widgets.** A board can add its own C++ widget class, constructed from Lua like any other (`parent:Name{...}`): `lvglModule.addWidget(install)` (up to `LvglModule::MAX_WIDGETS` = 8, set before the sandbox runs). `install(lua_State*)` runs on every `bind`, once luavgl is loaded, so it must be idempotent — the sandbox clears globals made after boot at each app load, so a helper global an installer sets is put back for every app: it adds a constructor to luavgl's `"widgets"` registry table (every object's method lookup falls through to it; build with `luavgl_obj_create_helper`) and creates the class's metatable with `luavgl_obj_newmetatable`, so the widget's own `set` takes its own keys and hands the rest to `luavgl_obj_set_property_kv`. It leaves the stack as it found it. luavgl itself is unchanged: this is its public API.

**`lvgl.bind(name)` is also the ownership claim** ([bind is the claim](#bind-is-the-claim-ownership)): it creates the display if needed, takes the target from whoever held it, and invalidates the whole active screen so the takeover repaints every pixel the other library left behind. While this module does NOT own the target, the flush callback returns without touching the panel and the display's refresh timer is paused — that is how a wiped, unowned tree can no longer race a blank frame onto the glass behind the incoming app. `onAppReset` releases the claim, uninstalls the theme Lua set, and replaces each display's active screen with a fresh one, deleting the old tree (luavgl invalidates Lua handles on C-side deletion). It then calls `luavgl_app_reset`, which deletes the app's timers and running anims (without their `done_cb`), its objects on the display layers and on screens it never loaded, and releases its theme styles and Styles: nothing of the outgoing app runs under the next one. A handle the app kept to a timer raises "timer is null". This needs a luavgl with `luavgl_app_reset`. Handle-level caching (one handle per display) stays luavgl's business. Themes are Lua's business: the module bakes none, and apps install their own via `h:set_theme{...}`.

### The system layer

Firmware can draw above whatever app is running, on any LVGL display, without an overlay claim and without suspending the app: a status strip, a voice indicator, a progress line. The layer is LVGL's own `lv_layer_sys` of that display — objects above every screen, composed into the app's frames and redrawn only where they change.

```cpp
lv_obj_t* layer = lvglModule.systemLayer("main");   // after sandbox.setup() (LVGL is initialised there)
lv_obj_t* strip = lv_obj_create(layer);             // build with LVGL's C API, on the loop task
```

- **`systemLayer(name)`** returns the layer, creating the display then if no app has bound it yet (the layer must be able to draw at boot), or `nullptr` for an unknown name or a display with no panel. From the first call the module is updated with no app loaded (`runsWithoutApp`).
- **Kept across apps.** App reset replaces screens and `luavgl_app_reset` deletes only objects Lua created, so the firmware's objects stay.
- **Hidden from Lua.** Display handles lose `get_layer_sys`, and luavgl's display list (`lvgl.disp.get_next`, a handle's `get_next`) skips system-only displays. Done in Resident; luavgl is unchanged.
- **When it draws** is `SystemLayerGate`'s decision (`ResidentSystemLayer.h`, native-tested), made once per update: with an app owning the target (`lvgl.bind`), the app's frames carry the layer, as without one, and it waits out a suspension with the app. With nobody owning it, the glass shows whatever the board's own display driver last drew (boot text, an idle screen): the layer draws over that while it has a visible child, and nothing else does. When it starts, whatever LVGL had pending (its own empty screen, the areas objects crossed while hidden) is rendered and dropped first. When it empties, the target's driver repaints its content (`DisplayDriver::restoreContent`). With another library owning the target (`lgfx.bind`) the layer stands down.
- A child counts as visible unless it is `LV_OBJ_FLAG_HIDDEN` or fully transparent; hide the layer's content rather than leaving an empty object on it.
- **`repaintSystemLayer(name)`**: a board whose display driver draws its own content straight to the glass (status text with no app) calls this after drawing, so the layer, which that drawing covered, is redrawn on top. A no-op unless the layer is showing over a glass nobody owns.

**`addSystemDisplay(name, panel[, opts])`** declares a display only the firmware draws on — a status glass no app may reach. It is not registered in `RenderTargets` (so `screens` does not list it), `lvgl.bind` refuses its name, luavgl's display list skips it, and it is never LVGL's default display. Its system layer is all it shows.

### `store` module

An app-scoped **persistent** KV slot of scalars — state here survives `loadApp` (same identity) and reboot. RAM-backed with debounced write-through to the persistent store (NVS on device): at most one write per ~2 s of mutation quiet, plus a flush at least every 30 s while dirty (so an app that mutates on every tick still persists), on app unload, and at capture start.

| Function | Returns | Description |
|----------|---------|-------------|
| `store.get(key)` | string \| number \| boolean \| nil | Value for `key`, `nil` if absent |
| `store.set(key, value)` | boolean | Set a scalar (string/number/boolean). `nil` deletes. `false` if the value is non-scalar or the write would exceed the budget (rejected whole — no partial writes) |
| `store.keys()` | array | All keys currently in the slot |
| `store.clear()` | — | Empty the slot |
| `store.remaining()` | integer | Bytes left in the persisted budget (0 when at/over) |

**Scoping / reset policy:** the slot is namespaced by an app identity the server provides on the load message — `{channel:"system", type:"app", code:"...", storeNs:"<id ≤32 chars>"}`. Loading with the **same** `storeNs` preserves the slot; a **different** `storeNs` clears it first (persisted immediately); missing `storeNs` uses the shared default namespace `"app"`. The namespace is persisted alongside the data, so the policy holds across reboots. Direct C++ `loadApp()` calls leave the namespace unchanged.

**Budget:** total persisted size (namespace + keys + values, serialized) is capped at `RESIDENT_STORE_JSON_MAX` (default 2048 bytes, build-flag overridable).

### `datetime` module

Python 3's [`datetime`](https://docs.python.org/3/library/datetime.html), Lua-shaped: the same constructors, fields, methods and arithmetic, so an author (or a model) who knows Python already knows it — "tomorrow", "days until", "the same day" are one expression each. `datetime(...)` and `datetime.datetime(...)` both construct (the module is callable, and is its own `datetime.datetime`).

Where it departs from Python, it is for the VM (`LUA_32BITS`) or the device:

- **Whole seconds.** No microseconds; `timestamp()` and `total_seconds()` return integers.
- **Two zones, every value aware.** A datetime is local (the zone `Sandbox::setTimezone` resolved, DST applied per instant; UTC until one is set) or `datetime.UTC` (also `datetime.timezone.utc`). There are no naive datetimes: a constructed one is local unless given `tz`.
- **Years 1..9999 by ordinal; epoch seconds stop at 2038.** Dates are proleptic-Gregorian ordinals, so date arithmetic never overflows. What needs epoch seconds — `now`, `timestamp()`, a local `utcoffset()`/`tzname()`/`isoformat()`, comparing or subtracting across zones, `astimezone` — is int32 and raises past 2038-01-19 (and before 1901-12-13).
- **`tostring`** is Python's `str()` without the offset (`2026-10-05 13:05:09`), so it never needs the instant; `isoformat()` carries it.
- **`datetime.today()` returns a date** (Python's `datetime.today()` is a datetime; `datetime.date.today()` works as in Python).
- **`datetime.synced()`** is not Python: until the network sets the clock, `now()` reads 1970.

| Constructor | Returns |
|-------------|---------|
| `datetime.now([tz])` | datetime: now, local or `datetime.UTC` |
| `datetime.today()` / `datetime.date.today()` | date: today, local |
| `datetime(y, mo, d[, h, mi, s[, tz]])` | datetime; fields default to 0, `tz` to local |
| `datetime.date(y, mo, d)` | date |
| `datetime.date.fromordinal(n)` | date (0001-01-01 is 1) |
| `datetime.timedelta{ weeks, days, hours, minutes, seconds }` | timedelta; a bare number is days, `timedelta(days, seconds)` as Python. Fractions round to the second. |
| `datetime.fromtimestamp(secs[, tz])` | datetime for epoch seconds |
| `datetime.synced()` | boolean: the wall clock has been set |

| Value | Fields | Methods |
|-------|--------|---------|
| datetime | `year month day hour minute second tzinfo` | `weekday()` (Monday = 0), `isoweekday()` (Monday = 1), `toordinal()`, `date()`, `timestamp()`, `strftime(fmt)`, `isoformat([sep])` (`2026-10-05T13:05:09+01:00`), `replace{ year, month, day, hour, minute, second, tzinfo }`, `astimezone([tz])` (no argument: local), `tzname()` (`"BST"`), `utcoffset()` (a timedelta) |
| date | `year month day` | `weekday()`, `isoweekday()`, `toordinal()`, `strftime(fmt)`, `isoformat()`, `replace{ year, month, day }` |
| timedelta | `days`, `seconds` (normalised to 0..86399, the sign on `days`, as Python) | `total_seconds()` |

**Arithmetic and comparison** are Python's for aware values. datetime ± timedelta and date ± timedelta (which uses `.days`) give the same kind; datetime − datetime and date − date give a timedelta; timedelta supports `+ -`, unary `-` and `* integer`. Two datetimes in the same zone compare and subtract on the wall clock (Python ignores the offset when both share a tzinfo), so local noon plus a day is noon the next day across a DST change; in different zones they go through UTC. A date never equals a datetime, and ordering one against the other raises. A wall time that a DST change skips or repeats resolves as the zone library does (ezTime: the skipped hour as DST, the repeated hour as its first occurrence).

**strftime** is `ResidentTimeCore.h`'s, shared with `time`: `%a` `%A` (weekday, short/full) · `%b` `%B` (month) · `%c` (`Mon Oct  5 13:05:09 2026`) · `%d` (`05`) · `%e` (` 5`) · `%H` `%I` (hour, 24/12) · `%j` (day of year) · `%m` · `%M` · `%p` (`AM`/`PM`) · `%S` · `%U` `%W` (week of year, from Sunday/Monday) · `%w` (weekday, **Sunday = 0**, as C) · `%x` (`10/05/26`) · `%X` (`13:05:09`) · `%y` `%Y` · `%Z` (`BST`) · `%z` (`+0100`) · `%%`. C locale; unknown directives pass through; output capped at 255 bytes. A date's `%Z` and `%z` are empty, as in Python.

**Errors** name the call and point at the app's line: `datetime.date: month must be 1..12`, `datetime.timedelta: no field 'hour' (weeks, days, hours, minutes, seconds)`, `unsupported operand types for +: 'date' and 'number'`.

```lua
function on_tick(ctx, dt_ms)
    if not datetime.synced() then return end           -- still 1970: draw nothing yet
    local now = datetime.now()
    local label = now:strftime("%a %H:%M")             -- "Mon 13:05"
    local morning = now.hour < 12
    local today = datetime.today():toordinal()         -- a per-day key that changes at local midnight
end

-- Days until a date, and the next local midnight:
local left = (datetime.date(2026, 12, 25) - datetime.today()).days
local midnight = datetime.now():replace{ hour = 0, minute = 0, second = 0 } + datetime.timedelta(1)
local wait = (midnight - datetime.now()):total_seconds()
```

**Cost.** The module is Lua (`src/ResidentDatetime.h`) over private C primitives, about 38 KB of Lua heap once loaded (64-bit host figure; less on the device). `datetime` starts as an empty stub that loads the module into itself on first touch, and every app load installs a fresh stub, so an app that never uses it pays nothing and no app sees another's changes to it.

### `time` module

Modelled on Python 3's [`time`](https://docs.python.org/3/library/time.html), with MicroPython's answers where the VM's numbers bite: Lua here is built with `LUA_32BITS` (32-bit integers *and* floats), so wall-clock seconds are integers and elapsed time is a wrapping millisecond counter. A float seconds-since-boot would lose its milliseconds within hours of uptime, which is why there is deliberately no `time.monotonic()`.

| Function | Returns | Description |
|----------|---------|-------------|
| `time.ticks_ms()` | integer | A millisecond counter that **wraps**. Only a difference taken with `ticks_diff` means anything. |
| `time.ticks_diff(a, b)` | integer | `a - b` in milliseconds, correct across the wrap (for spans under ~24.8 days either way). |

Ticks are the monotonic clock, and are not deprecated: `datetime` has no equivalent (Python keeps `monotonic` in `time` too), they do not jump when the wall clock is set, and `ctx.time_ms`, a plain count since load, goes wrong after ~24.8 days of uptime.

```lua
local started = time.ticks_ms()
-- ... later ...
if time.ticks_diff(time.ticks_ms(), started) > 5000 then --[[ 5 s have passed ]] end
```

**Deprecated: the calendar half.** These still work unchanged, and each logs `[deprecated] <call>: use <replacement>` once per app load, on `log.warn`'s line:

| Deprecated | Use | Notes |
|------------|-----|-------|
| `time.time()` | `datetime.now():timestamp()` | Integer epoch seconds, UTC |
| `time.localtime([secs])` | `datetime.now()` / `datetime.fromtimestamp(secs)` | struct_time in the local zone |
| `time.gmtime([secs])` | `datetime.now(datetime.UTC)` / `datetime.fromtimestamp(secs, datetime.UTC)` | struct_time in UTC |
| `time.mktime(t)` | `datetime(y, m, d, ...):timestamp()` | Local struct_time → epoch; out-of-range fields carry as C's `mktime` |
| `time.strftime(fmt[, t])` | `dt:strftime(fmt)` | `t` defaults to `localtime()` |
| `time.synced()` | `datetime.synced()` | |

A struct_time is a plain table: `tm_year`, `tm_mon` (1..12), `tm_mday`, `tm_hour`, `tm_min`, `tm_sec`, `tm_wday` (0..6, Monday = 0), `tm_yday` (1..366), `tm_isdst`, `tm_zone` (`"BST"`), `tm_gmtoff` (seconds east of UTC). `mktime`/`strftime` need `tm_year`, `tm_mon` and `tm_mday`, and recompute weekday and yearday.

For animation, `ctx.time_ms` (milliseconds since the app loaded) is still the simplest clock.

### `screens` module

The screens of the board's display drivers ([`DisplayDriver`](#residentdisplaydriver)): their facts and their settings. Always present.

| Function | Returns | Description |
|----------|---------|-------------|
| `screens.list()` | array | Every screen, in registration order: `{ name, w, h, shape, depth, scheme, dpi?, group? }` |
| `screens.get(name)` | table or nil | That, plus the screen's current settings and status (e.g. `brightness`, an e-paper panel's `busy`/`pending`); `nil` for no such screen |
| `screens.set(name, settings)` | — | Apply `{ key = value, ... }`. A key the screen does not have raises, naming it. Standard keys: `brightness`, `contrast` (0..1); a one-bit screen adds its own |
| `screens.refresh(name)` | boolean | An e-paper panel's "update now"; `false` for a screen with no such thing |

`depth` is 16 for a colour screen, 8 for one that shows greys only (a colour appears as the grey of its lightness) and 1 for a one-bit glass. `scheme` is `"dark"` for glass that emits light (blank is unlit) and `"light"` for glass that reflects it (blank is the paper). Screens with the same nonzero `group` share a knob — one backlight rail behind three key caps — so setting one sets them all. Settings reset to the board's defaults whenever an app loads.

```lua
for _, s in ipairs(screens.list()) do log.info(s.name .. " " .. s.w .. "x" .. s.h) end
screens.set("main", { brightness = 0.4 })
```

### Driver-provided modules

Each extension is registered as a global table named by `Extension::name()`. For example, a driver returning `"imu"` from `name()` makes `imu.accel()` available:

```lua
function on_tick(ctx, dt_ms)
    local ax, ay, az = imu.accel()
    log.info("ax=" .. tostring(ax))
end
```

See [Writing a Driver](#writing-a-driver) for the C++ side of this.

---

## Message Protocol

This section describes the reserved types on the legacy un-channelled path (no `channel` field) — see [Channel routing](#channel-routing) for the full envelope picture, including the `"app"` data plane and custom channels. Resident routes three JSON message types (`app`, `app_event`, `forget`) internally on this path — they never reach the user's `onMessage(cb)` callback. Any other type is forwarded to `onMessage` if registered. The `"system"` channel handles `app`/`forget` identically (same `loadApp`/`clearPersistedApp` calls, same deferral and description-display behavior), adds `chunk`/`framework`/`hello`/`goodbye`, and has no `app_event` — the app data plane is `channel:"app"`.

### `app` — load a Lua app

```json
{ "type": "app", "code": "function on_tick(ctx, dt_ms) ... end" }
```

Calls `Sandbox::loadApp(doc["code"])`. Any previously running app is stopped first.

### `app_event` — send an event to the running app

```json
{ "type": "app_event", "name": "color_change", "data": { "hue": 180 } }
```

Calls `Sandbox::sendAppEvent(name, dataJson)`. The event arrives in Lua as `on_event(ctx, event)` with `event.data` set to the parsed `data` object.

### `forget` — clear the persisted app

```json
{ "type": "forget" }
```

Calls `Sandbox::clearPersistedApp()`. The next boot will not restore any app. Equivalent to calling `clearPersistedApp()` directly.

### App persistence

The last app that loads successfully — compiles **and** runs `init()` without error — is saved to flash (NVS) and auto-reloaded on the next boot.

Once the device is reachable — **connected**, or immediately in standalone mode — if a saved app exists the status display shows the device identity with a 20-second countdown before loading it (while connecting, the usual connection-status text shows instead). A networked device that never connects stays on the connection screen and does not auto-load.

```
Device ID: <deviceId>
Type: <deviceType>

20s
```

You need the device ID to push apps to the device, so the countdown is a reminder. It is a timer (not press-to-continue) because not every board has a button. An app arriving over the network also ends the countdown (it loads the incoming app). If a `SystemButton` is configured, then during the countdown a **tap** loads the saved app immediately and a **long press** (≥1s) forgets it — the device then settles on the ready screen with nothing to restore.

When **no** app is loaded — a fresh device, or after a load fails — the status display rests on the same identity screen without the countdown line:

```
Device ID: <deviceId>
Type: <deviceType>
```

This "ready" screen appears once the device is reachable (connected, or immediately in standalone mode); while connecting, the usual connection-status text shows instead, and while an app runs the app owns the screen.

If a saved app fails to load — for example after the firmware was reflashed with a changed runtime surface — it is discarded and the device falls back to the ready screen (telemetry `persist_load_failed`).

Config fields related to persistence:

- `persistApps` (default `true`) — turn persistence off for a build.
- `systemButton` (`Resident::SystemButton*`, default `nullptr`) — a button the runtime polls to skip the countdown.
- `persistentStore` (`Resident::PersistentStore*`, default `nullptr`) — override the backing store; `nullptr` uses NVS on device.

Send `{"type":"forget"}` (or call `clearPersistedApp()`) to wipe the saved app.

#### App quarantine

A saved app that crashes the device would otherwise crash it again on every boot. The sandbox counts the crashes and stops running an app that keeps causing them.

- **What counts.** The sandbox arms a small record just before an app's `init()` runs, and disarms it when no app is running. An abnormal reset while it is armed — a panic, a watchdog reset or a brownout — counts one crash. A deliberate restart does not: `esp_restart()` (OTA, a host asking for a restart) reads back as a software reset, and a software, reset-pin or host-triggered reset is not counted whatever the record says. The record is armed for as long as an app is loaded, so a crash in firmware code while an app runs counts against that app too. A power cycle starts the count from zero.
- **Where it lives.** The record is in RTC no-init memory, which survives a reset but not a power cycle, so nothing is written to flash per boot. Builds without RTC memory (native tests, simulators) keep it in ordinary memory, so nothing survives a reset and nothing ever trips.
- **Tripping.** After `appCrashLimit` (default 3) crashes of the same app, with no other app crashing in between, the app's source hash and the crash count are stored in the `PersistentStore` quarantine slot (NVS key `resident/quarantine`), telemetry `app_quarantined` (error `"3 consecutive crashes"`) is emitted, and the app is not restored. Its source stays saved. The count belongs to the app that crashed: running another app in between (the saved app restored at boot, say) neither clears it nor adds to it, and the same app re-sent by a host keeps counting. An app is identified by the exact bytes of its source, so a host that changes any byte sends a different app with a count of its own; a host that reads `quarantined` in the hello should not re-send the same source.
- **Clean running.** An app that runs for `appCleanMs` (default 10 minutes) without a crash has its own count cleared.
- **While quarantined.** A load of the same source is refused before anything is torn down (telemetry `app_quarantined`, error `"load refused"`), the [hello](#hello)'s `app` carries `quarantined: {crashes}`, and the identity screen gains a first line:

```
App paused
Device ID: <deviceId>
Type: <deviceType>
```

  There is no boot countdown for a quarantined app, on any board: the device goes straight to the screen above and stays there. The app cannot be started from the device: the system button neither runs it (a tap) nor forgets it (a long press).
- **Clearing it.** Only `forget` (`clearPersistedApp()`), which clears the saved app, the quarantine and the count, or a successful load of a different app sent by a host. Restoring the saved app at boot does not clear it, since the app that crashed may never have been saved (a crash in `init()` comes before the save). A load of the same source stays refused.

A custom `PersistentStore` keeps quarantines across reboots by overriding `saveQuarantine`/`loadQuarantine`/`clearQuarantine`; without them a quarantine holds only for the boot it tripped in.

### Telemetry (outgoing)

Every telemetry emission goes out TWO ways:

1. **On the wire, by default**: a channelled control-plane frame, queued and
   drained from `loop()` (emissions often happen in the receive context, where
   a direct send would be a reentrant WS write):

```json
{ "channel": "system", "type": "telemetry",
  "data": { "name": "compile_error", "generationId": "1a2b3c", "error": "..." } }
```

   The queue is a bounded ring (8 slots, 7 usable); while unsendable
   (offline), overflow drops the oldest. Sends route through the system sink
   when one is set (`setSystemSink` — the control-plane mirror of
   `setEventSink`), else the transport.

2. **Via `TelemetryCallback`**, when one is set — a flat format, for boards
   that route telemetry themselves:

```json
{ "type": "telemetry", "generationId": "1a2b3c", "name": "app_compiled", "data": {} }
{ "type": "telemetry", "generationId": "1a2b3c", "name": "runtime_error", "data": { "error": "..." } }
```

| Telemetry name | Trigger |
|----------------|---------|
| `app_received` | `loadApp` called |
| `app_compiled` | App compiled successfully |
| `compile_error` | Compilation or execution failed; `data.error` contains the message, which gives the position as `app:<line>:` (a chunk's error says `chunk:<line>:`, the framework's `framework:<line>:`). Apps, chunks and the framework load as Lua source only: a precompiled binary chunk is refused with "attempt to load a binary chunk" |
| `runtime_error` | A Lua callback threw an error. `on_tick` errors are rate-limited (see [Limits](#limits)); `init` and `on_event` errors are emitted immediately. |
| `log_error` | App called `log.error(msg)` |
| `slow_dispatch` | A dispatch outlived `executionSoftDeadlineMs`; `data.error` says how long it took. Rate-limited (see [Limits](#limits)) |
| `app_throttled` | The app ran into the hard deadline three times inside 30 s and was suspended (see [The execution guard](#the-execution-guard)) |
| `app_restored` | A persisted app was successfully restored on boot |
| `persist_load_failed` | A persisted app failed to load on boot and was discarded |
| `persist_too_big` | An app was too large to save to the persistent store |
| `app_quarantined` | An app was quarantined after consecutive crashes (`data.error` `"3 consecutive crashes"`), or a load of a quarantined app was refused (`"load refused"`). See [App quarantine](#app-quarantine) |
| `store_full` | An over-budget `store.set` was rejected; `data.error` carries the key (once per key per app load) |
| `framework_applied` | A framework (built-in or slot update) loaded successfully |
| `framework_error` | A framework chunk failed to compile or run; `data.error` carries the message. A failing slot blob is discarded and the built-in runs |
| `dropped` | The drop counter's periodic report; `data.count` = items silently dropped since boot (ring overflow, oversize payloads, rate limits, closed legacy paths). At most one report per minute, only when changed |

The wire path needs no wiring; the callback is there for boards that want an additional sink.

### Hello

On every transport connect the sandbox queues a device hello — the device announcing itself so the host never has to assume its shape — drained by `loop()` (never sent from the connect context):

```json
{ "channel": "system", "type": "hello", "data": {
  "protocol": 1,
  "deviceType": "m5stick", "firmware": "1.4.0", "bootId": "9f2c11a0",
  "profile": "m5stick@2",
  "limits": { "eventBytes": 1024, "eventNameBytes": 31, "replyBytes": 1024,
              "storeBytes": 2048, "storeNsChars": 32, "eventsPerSec": 5 },
  "app": { "storeNs": "oracle", "generationId": "g1" }
} }
```

- `protocol` is `RESIDENT_PROTOCOL_VERSION` — the whole compatibility story. There is deliberately no feature list: chunk support is part of protocol version 1, telemetry needs no advance notice, and capture announces itself via its bracket. A genuinely optional capability introduces its own hello field when it exists.
- `firmware` / `profile` come from `SandboxConfig::firmwareVersion` / `profileRef` (omitted when unset).
- `limits` are the build's actual constants — hosts should size payloads against them instead of assuming.
- Deliberately absent: surfaces, sensors, driver modules — authoring facts, whose one authority is the document behind `profile`. The hello carries only what a host needs to operate the session.
- `app` describes what is running (or persisted and awaiting the boot countdown): its store namespace, plus `generationId` only when the wire stamped one (a restored app's self-generated id is omitted). While an app is [quarantined](#app-quarantine), `app` is present even though nothing runs, and carries `"quarantined": {"crashes": 3}` — the number of consecutive crashes that tripped it. A host that re-sends an app on reboot should not re-send it while `quarantined` is present: the load would be refused.
- `sandbox.requestHello()` re-queues it at any time.

A host hello may answer on the same channel: `{ "channel":"system", "type":"hello", "data": { "protocol":1, "tz":"Europe/London" } }`. The sandbox applies `tz` and records receipt (`sandbox.hostHelloSeen()`). Receipt also **closes the legacy paths**: a host that speaks hello has no business sending un-channelled frames or the `app_event` wrapper, so both are dropped and counted from then on. A host that never hellos keeps them.

Inbound `{ "channel":"system", "type":"goodbye" }` is logged.

---

## Framework modules

Privileged runtime code the sandbox hosts OUTSIDE the app — for board families that ship a Lua framework their apps program against. Resident is generic here: it hosts; it never interprets.

```cpp
Resident::SandboxConfig::FrameworkConfig fw;
fw.name = "myfw";          // announced in the hello — data, not semantics
fw.version = 3;
fw.source = MYFW_LUA;      // the built-in copy (cold-start default)
cfg.framework = fw;
```

**The environment boundary.** The framework chunk runs in a private environment whose `__index` is `_G`: it reads every baseline global, but its own assignments stay local — app code cannot reach them. Writing through `_G` is the explicit app-facing act: `_G.api = {...}` installs API for apps. The environment also holds the one capability apps never get: `runtime.send(name, data, opts?)` — the control-plane mirror of `events.send` (same queue, same three-state return), publishing on `channel:"runtime"`. Hosts can therefore trust runtime-channel traffic: no app-level code can forge it. In the other direction, an incoming frame reaches the runtime plane only through `handleRuntimeMessage`, never by stamping `channel:"runtime"` on a frame handed to `handleAppMessage` (see [Channel routing](#channel-routing)).

**Lifecycle hooks** (all optional; looked up in the framework env after its chunk runs):

| Hook | When | Contract |
|------|------|----------|
| `framework_install()` | Before each app chunk runs (after the fresh-environment reset) | (Re)install the framework's app-facing API into `_G` |
| `framework_tick(ctx, dt_ms)` | Every tick, before the app's `on_tick` | Same ctx shape as app callbacks |
| `framework_event(ctx, e)` | Every event, before the app's `on_event` | Return `true` to consume — the app never sees it |
| `framework_app_loaded()` | After an app loads successfully | — |

Under a framework, an app **need not** define any lifecycle global (`init`/`on_tick`/`on_event`) — an app defining none is normally rejected, and an active framework relaxes that, because validity is the framework's business. Apps may still define them: the framework's hooks run first, then the app's callbacks. Events are accepted and dispatched to the framework even when the app has no `on_event`.

**The framework slot.** `{channel:"system", type:"framework", name, version, code}` installs a replacement, persisted via the `PersistentStore` framework-slot virtuals (NVS key `resident/framework`) and loaded at boot in preference to the built-in. Empty `code` clears the slot and reverts to the built-in. A slot blob that fails to load is discarded (`framework_error`) and the built-in runs. Because only the system channel can carry this message, no sandboxed code — app or framework — can replace the framework. Each hello announces `framework: {name, version, source: "builtin"|"slot"}`, which is how a host decides to push an update.

Errors in framework hooks are contained like app errors (`runtime_error`, dispatch dies, everything survives), and every hook runs under the execution guard.

## The execution guard

Every protected Lua call — `init`, one tick, one event, one chunk, each framework hook — runs inside an arm/disarm pair. Exceeding the guard aborts *that dispatch* with a `runtime_error`; the app and the device carry on. Nested protected calls share the outermost dispatch's guard, so an inner call never gets a fresh deadline.

`SandboxConfig::executionDeadlineMs` is the hard guard: a wall-clock deadline in milliseconds, defaulting to `1000`, with `0` leaving the dispatch unguarded. It is available on every platform — a one-shot `esp_timer` on device, a worker thread on host.

It defaults on because lazy arming makes it free until it fires, and because the thing it protects is the loop itself: a wedged `on_tick` holds the loop OTA is driven from, so a bad app push would otherwise take away the mechanism you recover the device with. `1000` leaves roughly 2x headroom over the heaviest legitimate dispatch measured on an ESP32-S3. Raise it for a board whose apps legitimately run longer; set `0` to opt out.

The abort rides a Lua hook, so it always lands on a VM instruction. The hook is installed by the one-shot timer once the deadline has passed, so the abort lands at or after it, never before; the message is `execution deadline exceeded (N ms)`.

Once installed, the hook raises on every instruction until the dispatch returns, so app code cannot catch its way past the deadline:

- A `pcall` or `xpcall` that catches the abort gets only as far as its next instruction, which raises again.
- Lua that runs while the abort unwinds stops at its first instruction. That covers `__close` handlers and `__gc` finalizers.
- A Lua `xpcall` message handler is not called once the deadline has passed. The error passes through as it is. Otherwise each handler would raise inside the raise that called it, nesting C frames until Lua's C-stack limit. A C handler such as `debug.traceback` is still called.
- Coroutines are covered too. A Lua hook belongs to one thread, so the sandbox wraps `coroutine.resume`, `coroutine.wrap` and `coroutine.close` to track which thread is running. The timer hooks that thread, and a coroutine resumed after the deadline is hooked before it runs. This holds wherever the coroutine was created: before the dispatch, during it, or inside another coroutine.

**Throttling.** An app that keeps running into the deadline costs the loop a whole deadline every time. The third hard abort inside 30 seconds (`HARD_ABORT_LIMIT` inside `HARD_ABORT_WINDOW_MS`) suspends the app with `suspendApp()`. It emits an `app_throttled` telemetry event and a `[WARN]` line. The app stays suspended until the next app load or a `resumeApp()`; overlay churn does not resume it. Each app load clears the count.

`executionSoftDeadlineMs` is independent of it and available on every platform. Elapsed time is compared against it at disarm. A dispatch that outlives it is allowed to finish, and is reported in two ways: on the `[WARN]` line `log.warn` writes to, and as a `slow_dispatch` telemetry event. Reports are rate-limited to `SLOW_DISPATCH_MAX_BURST`, then one per `SLOW_DISPATCH_COOLDOWN`. Nothing is aborted.

**What the guard does not bound.** The hard deadline cannot interrupt a dispatch blocked inside a C binding — no Lua instruction executes, so no hook fires. Only the soft deadline sees that time, and only once the binding has returned. Both limits measure elapsed wall-clock time rather than CPU time, so a dispatch held off by a higher-priority task overshoots by however long it was descheduled and aborts when the Lua task next runs. Nothing bounds the total across one `loop()` iteration: each protected call arms its own guard, so a single iteration can spend several deadlines.

## Writing a Driver

A Driver exposes hardware to Lua and optionally fires events back into `on_event`. Inherit from `Resident::Driver`, implement `name()` and `registerModule()`, and use `sendEvent()` to push events.

```cpp
#include <ResidentDriver.h>
#include <ResidentLuaModule.h>

extern "C" {
  #include "lua/lua.h"
  #include "lua/lauxlib.h"
}

class ButtonDriver : public Resident::Driver {
public:
    explicit ButtonDriver(int pin) : _pin(pin) {}

    const char* name() const override { return "button"; }

    void begin() override {
        pinMode(_pin, INPUT_PULLUP);
    }

    void update() override {
        bool pressed = (digitalRead(_pin) == LOW);
        if (pressed && !_wasPressed) {
            Resident::EventField fields[] = {
                { "pin", Resident::EventField::INT, { .i = _pin } },
            };
            sendEvent("button", fields, 1);
        }
        _wasPressed = pressed;
    }

    void registerModule(Resident::LuaModule& m) override {
        m.method<ButtonDriver, &ButtonDriver::luaIsPressed>("is_pressed");
    }

    int luaIsPressed(lua_State* L) {
        lua_pushboolean(L, _wasPressed);
        return 1;
    }

private:
    int  _pin;
    bool _wasPressed = false;
};
```

Register the driver with the sandbox:

```cpp
ButtonDriver btn{9};

Resident::SandboxConfig makeConfig() {
    Resident::SandboxConfig cfg;
    cfg.extensions = {&btn};
    return cfg;
}
```

Then in Lua:

```lua
function on_event(ctx, event)
    if event.name == "button" then
        log.info("button pin=" .. tostring(event.data.pin))
    end
end
```

If the driver also implements `SystemDisplay`, declare `Driver` first — see [Inheritance ordering rule](#inheritance-ordering-rule).

---

## Writing an Extension

Use `Extension` (not `Driver`) when you only need a Lua module with no hardware events.

```cpp
#include <ResidentExtension.h>
#include <ResidentLuaModule.h>

extern "C" {
  #include "lua/lua.h"
  #include "lua/lauxlib.h"
}

class StorageExtension : public Resident::Extension {
public:
    const char* name() const override { return "storage"; }

    void registerModule(Resident::LuaModule& m) override {
        m.method<StorageExtension, &StorageExtension::luaGet>("get")
         .method<StorageExtension, &StorageExtension::luaSet>("set");
    }

    int luaGet(lua_State* L) {
        const char* key = luaL_checkstring(L, 1);
        // read from persistent store, push result
        lua_pushstring(L, readValue(key));
        return 1;
    }

    int luaSet(lua_State* L) {
        const char* key = luaL_checkstring(L, 1);
        const char* val = luaL_checkstring(L, 2);
        writeValue(key, val);
        return 0;
    }

    void onAppReset() override {
        // called before each new app loads — clear any per-app state
    }

private:
    const char* readValue(const char* key);
    void writeValue(const char* key, const char* val);
};
```

In Lua:

```lua
function init(ctx)
    local saved = storage.get("color")
    if saved then
        log.info("restored color: " .. saved)
    end
end
```

---

## Vendoring consumers (ESP-IDF)

Resident's ESP-IDF `CMakeLists.txt` REQUIRES list defaults to ESP Component
Registry-namespaced names (`inanimate__courier`, `bblanchon__arduinojson`).
If your project vendors courier / ArduinoJson / Esp32Lua under bare
directory names rather than fetching them via the registry, override the
names from your project's root `CMakeLists.txt` BEFORE the
`include($ENV{IDF_PATH}/tools/cmake/project.cmake)` line:

~~~cmake
set(RESIDENT_COURIER_DEP     "courier"     CACHE STRING "" FORCE)
set(RESIDENT_ARDUINOJSON_DEP "ArduinoJson" CACHE STRING "" FORCE)
~~~

Or pass on the `idf.py` command line: `idf.py -DRESIDENT_COURIER_DEP=courier ...`.

The four cache vars are:

| Cache var | Default | Override to (vendored) |
|-----------|---------|------------------------|
| `RESIDENT_COURIER_DEP` | `inanimate__courier` | `courier` |
| `RESIDENT_ARDUINOJSON_DEP` | `bblanchon__arduinojson` | `ArduinoJson` |
| `RESIDENT_EZTIME_DEP` | `""` (empty) | `ezTime` |
| `RESIDENT_ESP32LUA_DEP` | `Esp32Lua` | `Esp32Lua` (already bare) |

`RESIDENT_EZTIME_DEP` defaults empty because `inanimate__courier` already
bundles ezTime via CMake FetchContent on the registry path — no separate
component is needed. Vendoring consumers who manage ezTime as a standalone
component (e.g. via a git submodule) should set `RESIDENT_EZTIME_DEP=ezTime`
so that ESP-IDF's strict header-required-component check passes.

`arduino-esp32` is hard-coded as `espressif__arduino-esp32` — vendoring
consumers don't typically vendor it; it comes from the registry on both paths.

PlatformIO consumers are unaffected — these cache vars only apply to the
ESP-IDF CMake component graph.

---

## Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `Extensions::MAX` | `16` | Maximum extensions per sandbox |
| `RenderTargets::MAX` | `8` | Maximum registered render targets per board |
| `Sandbox::TICK_INTERVAL` | `100 ms` | Lua `on_tick` interval (10 FPS) |
| `RESIDENT_EVENT_RING_SIZE` | `8` | Inbound event ring depth (one slot kept free, so 7 usable); oldest event is dropped when full. Build-flag overridable |
| `RESIDENT_EVENT_QUEUE_SIZE` | `16` | Outbound event queue depth (rate-limited / offline sends wait here). Build-flag overridable |
| `RESIDENT_EVENT_JSON_MAX` | `1024` | Event `data` buffer — bounds the `events.send` serializer, the incoming app-channel `data`, and each ring slot. Build-flag overridable; the ring grows by 8× any increase |
| `RESIDENT_STORE_JSON_MAX` | `2048` | Serialized size cap on the whole persisted `store` blob. Build-flag overridable |
| `StoreModule::STORE_NS_MAX` | `32` | Maximum `storeNs` length in characters |
| `RESIDENT_EVENT_NAME_MAX` | `31` bytes | Longest event name; `Event::name` holds it and its NUL. `publishEventEx` drops a longer name, an empty one, one with a control character, or one that is not UTF-8; an incoming event with a longer name is dropped and counted; a driver event name longer than this is truncated. Not a build flag: every device on a network must agree |
| `SandboxConfig::executionDeadlineMs` | `1000` | Wall-clock milliseconds per dispatch before abort (`0` = no hard guard) |
| `SandboxConfig::executionSoftDeadlineMs` | `0` | Wall-clock milliseconds per dispatch before reporting (`0` = no reporting) |
| `SLOW_DISPATCH_COOLDOWN` | `5000 ms` | Minimum interval between `slow_dispatch` reports after the initial burst |
| `SLOW_DISPATCH_MAX_BURST` | `3` | `slow_dispatch` reports allowed before the cooldown applies |
| `HARD_ABORT_LIMIT` | `3` | Hard aborts inside `HARD_ABORT_WINDOW_MS` that suspend the app (`app_throttled`) |
| `HARD_ABORT_WINDOW_MS` | `30000 ms` | Window the hard aborts are counted over |
| Event rate limit | `5/s`, burst `10` | Token bucket shared by `events.send`, `runtime.send` and `publishEvent` |
| `RUNTIME_ERROR_COOLDOWN` | `5000 ms` | Minimum interval between `runtime_error` telemetry emissions from `on_tick` |
| `RUNTIME_ERROR_MAX_BURST` | `3` | Number of `runtime_error` telemetry events allowed before rate-limiting kicks in |
