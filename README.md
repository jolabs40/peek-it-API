# peek-it API Documentation

> **If the Designer isn't enough for you...** if you're the kind of person who reads the ingredients on cereal boxes, who prefers `curl` over clicking buttons, who thinks a GUI is just a pretty face hiding the *real* power underneath — then welcome. You've found the heart of the beast.
>
> peek-it TV exposes a full REST API on port **8081** that lets you do everything the Designer does, and then some. Display notifications, manage templates, upload sounds, control Home Assistant entities, speak text aloud, draw charts, and even build TV menus navigable with a remote — all through simple HTTP calls.
>
> No SDK required. No library to install. Just you, your favorite HTTP client, and this document.
>
> *May the JSON be with you.*

---

## Table of Contents

- [Quick Start](#quick-start)
- [Authentication](#authentication)
  - [Pairing](#pairing)
- [1. Notifications](#1-notifications)
  - [Display a Notification](#display-a-notification)
  - [Delivery Response](#delivery-response)
  - [Close a Notification](#close-a-notification)
  - [Live-updating a notification](#live-updating-a-notification)
  - [Save as Template](#save-as-template)
  - [Display from Template](#display-from-template)
  - [Parameter Substitution](#parameter-substitution)
  - [Render to an Image](#render-to-an-image)
  - [Button Callbacks](#button-callbacks)
  - [Rate Limiting](#rate-limiting)
  - [Payload Size Limit](#payload-size-limit)
  - [Bonus payload field — `webhook_secret`](#bonus-payload-field--webhook_secret)
- [2. Widget Types](#2-widget-types)
  - [text](#text)
  - [image](#image)
  - [circle](#circle)
  - [video](#video)
  - [webview](#webview)
  - [svg](#svg)
  - [rect / ellipse / hexagon](#rect--ellipse--hexagon)
  - [line / arrow](#line--arrow)
  - [button](#button)
  - [menu](#menu)
  - [confetti](#confetti)
  - [bar](#bar)
  - [gauge](#gauge)
- [3. Widget Style Reference](#3-widget-style-reference)
  - [Position & Size](#position--size)
  - [Colors & Appearance](#colors--appearance)
  - [Gradients](#gradients)
  - [Typography](#typography)
  - [Focus States](#focus-states)
  - [Shadows](#shadows)
  - [Animations](#animations)
- [4. Animations (In/Out)](#4-animations-inout)
- [5. Sound](#5-sound)
  - [Sound in Notifications](#sound-in-notifications)
  - [List Sounds](#list-sounds)
  - [Upload Custom Sound](#upload-custom-sound)
  - [Delete Custom Sound](#delete-custom-sound)
  - [Preview a Sound](#preview-a-sound)
  - [Default Sound Config](#default-sound-config)
- [6. Text-to-Speech (TTS)](#6-text-to-speech-tts)
  - [Speak Text](#speak-text)
  - [Stop TTS](#stop-tts)
  - [TTS in Notifications](#tts-in-notifications)
- [7. Voice Assistant (HA Assist)](#7-voice-assistant-ha-assist)
  - [Start a Session](#start-a-session)
  - [Stop the Current Session](#stop-the-current-session)
  - [Reset the Conversation Context](#reset-the-conversation-context)
  - [List Available Pipelines](#list-available-pipelines)
  - [Assist Config](#assist-config)
- [8. Templates](#8-templates)
  - [Template Types](#template-types)
  - [List Templates](#list-templates)
  - [Load a Template](#load-a-template)
  - [Template Versions](#template-versions)
  - [Write a Custom Template](#write-a-custom-template)
  - [Save a Template](#save-a-template)
  - [Delete a Template](#delete-a-template)
  - [Rename a Template](#rename-a-template)
  - [Move a Template](#move-a-template)
  - [Export All (ZIP)](#export-all-zip)
  - [Import from ZIP](#import-from-zip)
- [9. SVG Management](#9-svg-management)
- [10. Home Assistant Integration](#10-home-assistant-integration)
  - [Configuration](#ha-configuration)
  - [Entity Widget (Real-time)](#entity-widget-real-time)
  - [Entity Info](#entity-info)
  - [Entity History](#entity-history)
  - [Chart Widget](#chart-widget)
  - [Camera Snapshot](#camera-snapshot)
  - [Camera Probe (Designer)](#camera-probe-designer)
- [11. HA Webhook Secret](#11-ha-webhook-secret-peek-it-ha-110)
- [12. Menu Widget (TV Overlay)](#12-menu-widget-tv-overlay)
  - [Anchoring (`anchor`)](#anchoring-anchor)
  - [Menu Structure](#menu-structure)
  - [Menu Item Types](#menu-item-types)
  - [D-pad Navigation](#d-pad-navigation)
  - [Menu Sizing](#menu-sizing)
  - [Toggle Polling](#toggle-polling)
- [13. Configuration](#13-configuration)
  - [Clock Overlay](#clock-overlay)
  - [Screen Dimming](#screen-dimming)
  - [Do Not Disturb (DND)](#do-not-disturb-dnd)
  - [Admin Mode](#admin-mode)
  - [Start Menu Override](#start-menu-override)
  - [Language](#language)
  - [Home Assistant Token](#home-assistant-token)
  - [Home Assistant IP](#home-assistant-ip)
- [14. Service Status](#14-service-status)
  - [Anti-kill protection](#anti-kill-protection-permissionskeepalive)
- [15. Logs](#15-logs)
- [16. Internationalization](#16-internationalization)
- [17. Overlay Behavior](#17-overlay-behavior)
  - [Notification Stack](#notification-stack)
  - [Anti Burn-in](#anti-burn-in)
  - [WebView Synchronization](#webview-synchronization)
- [18. Limits & Constraints](#18-limits--constraints)
- [19. Error Responses](#19-error-responses)
- [20. Bambu Lab Integration (LAN or Cloud)](#20-bambu-lab-integration-lan-or-cloud)
- [21. Reolink Cameras (LAN)](#21-reolink-cameras-lan)
  - [How detection works](#how-detection-works)
  - [Config](#reolink-config)
  - [Cameras](#cameras)
  - [Discovery & Identification](#discovery--identification)
  - [State, Snapshot & Preview](#state-snapshot--preview)
  - [Alert Card & Placeholders](#alert-card--placeholders)
- [22. Claude: Card Assistant and MCP Server](#22-claude-card-assistant-and-mcp-server)
  - [Connect your Claude](#connect-your-claude)
  - [Card Assistant](#card-assistant)
  - [MCP Server](#mcp-server)

---

## Quick Start

peek-it TV runs an HTTP server on port **8081** (configurable). All endpoints accept and return JSON unless stated otherwise.

**Base URL:** `http://<TV_IP>:8081`

**Display "Hello World" on the TV in 3 seconds:**

```bash
curl -X POST http://192.168.1.100:8081/api/notify \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_KEY" \
  -d '{
    "action": "DISPLAY",
    "duration": 5000,
    "elements": [
      {
        "type": "text",
        "content": "Hello World!",
        "style": { "left": 30, "top": 40, "width": 40, "height": 10, "size": 40, "color": "#FFFFFF" }
      }
    ]
  }'
```

That's it. You just pushed pixels to a TV from a terminal. Feel the power.

---

## Authentication

Every client has **its own API key**, obtained by [pairing](#pairing) and sent with each request. Keys are listed on the TV (Settings > Service) and revoked there one by one. As long as no device is paired, the TV refuses everything but the public endpoints (`403`).

| Header | Value |
|--------|-------|
| `X-API-Key` | The key of this client |

**Public endpoints** (no authentication required):

| Endpoint | Description |
|----------|-------------|
| `GET /` | Designer web UI |
| `GET /index.html` | Designer web UI |
| `GET /favicon.png` | Service favicon |
| `GET /api/status` | Service status |
| `GET /api` | Endpoint list |
| `POST /api/pair` | [Pairing](#pairing) |
| `GET /api/config/language` | Language preference |
| `GET /locales/{lang}.json` | Locale files |
| `GET /api/fonts/mdi.ttf` | Material Design Icons font |

All other endpoints require the `X-API-Key` header.

**CORS:** The server reflects the `Origin` header from the request (no wildcard `*`).

### Pairing

On the TV, open **Settings > Service > Pair a device**: a 6-digit code appears, valid for 5 minutes and usable once. Exchange it for a key:

```
POST /api/pair
```

```json
{ "code": "123456", "name": "My script" }
```

`name` is what the TV lists (default: the client's IP address).

```json
{ "status": "ok", "api_key": "…", "device_id": "…" }
```

The key is returned **this once**: store it. Errors: `403` `pairing_inactive` (no code on screen), `401` `invalid_code` (`locked: true` after 5 wrong codes), `429` (too many attempts).

`POST /api/pair/revoke-self` revokes the key that signs the request, for a clean disconnection.

---

## 1. Notifications

### Display a Notification

```
POST /api/notify
```

The main event. This endpoint is where the magic happens — send a JSON payload and watch your TV light up.

**Full payload structure:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `action` | string | `"DISPLAY"` | `DISPLAY` to show, `CLOSE` to dismiss |
| `duration` | integer | `10000` | Display time in milliseconds. `0` = persistent (stays until closed) |
| `source` | string | `"UNKNOWN"` | Source identifier (for logging) |
| `animationIn` | string | `"fade"` | Entry animation (see [Animations](#4-animations-inout)) |
| `animationOut` | string | `"fade"` | Exit animation |
| `priority` | string | `"normal"` | `normal` or `urgent`. `urgent` **bypasses DND** (see [Delivery Response](#delivery-response)) |
| `notification_id` | string | *null* | Optional id, remembered on `DISPLAY`; lets a later `CLOSE` target this exact notification, and keys [`update_in_place`](#live-updating-a-notification) |
| `update_in_place` | boolean | `false` | With a `notification_id`: refresh that notification instead of rebuilding the whole overlay stack (see [Live-updating a notification](#live-updating-a-notification)) |
| `sound` | string | *null* | Sound filename (e.g. `"01_notify.wav"`). `"none"` = silent |
| `soundVolume` | float | `1.0` | Volume 0.0 to 1.0 |
| `tts` | string | *null* | Text to speak aloud (see [TTS](#6-text-to-speech-tts)) |
| `ttsLang` | string | `"fr-FR"` | TTS language code |
| `ttsSpeed` | float | `1.0` | TTS speed (0.5 to 2.0) |
| `ttsPitch` | float | `1.0` | TTS pitch (0.5 to 2.0) |
| `ttsVolume` | float | `1.0` | TTS volume (0.0 to 1.0) |
| `template_id` | string | *null* | Load elements from a saved template UUID |
| `params` | object | *null* | Key-value pairs for parameter substitution |
| `callback_url` | string | *null* | URL to POST when a button is pressed |
| `save_as` | string | *null* | Persist the payload's `elements` as a custom template of this name **after** rendering (see [Save as Template](#save-as-template)) |
| `save_overwrite` | boolean | `true` | With `save_as`: `true` overwrites a same-named template; `false` appends a ` (2)` suffix |
| `elements` | array | `[]` | Array of widget elements (see [Widget Types](#2-widget-types)) |

### Delivery Response

`POST /api/notify` returns a JSON body that reports whether the notification actually reached the screen — useful for companion clients (peek-it-send, peek-it-ha) that need to fall back to a standard Android notification when the overlay is suppressed.

**Success (delivered):**
```json
{ "status": "ok", "delivered": true }
```

**Rejected (still HTTP 200 — the API call succeeded, but the overlay was suppressed):**
```json
{ "status": "ok", "delivered": false, "reason": "dnd_active", "fallback": "none" }
```

| `reason` | When it happens | `fallback` |
|----------|-----------------|------------|
| `dnd_active` | [DND mode](#do-not-disturb-dnd) is on **and** `priority` ≠ `urgent` | `none` |
| `overlay_permission_denied` | `SYSTEM_ALERT_WINDOW` revoked by the user | `notification` *(client should fall back to a standard Android notification)* |
| `empty_elements` | Payload had no `elements` and no resolvable `template_id` | `none` |
| `premium_required` | Only Premium widgets were present on a non-unlocked device (all stripped) | `upgrade` |

`CLOSE` actions are never rejected by this logic — they always return `{"status":"ok","delivered":true}` even when DND is on.

**Urgent priority bypasses DND.** A payload with `"priority": "urgent"` is shown even while DND is active and returns `delivered:true`. Any other value (`normal`, or absent) stays subject to DND.

**Premium gating.** On a device that has not unlocked Premium, Premium-only widgets (`video`, `webview`) are stripped before rendering. If *some* non-Premium widgets remain, the notification is delivered and the response carries an extra `"premium_blocked": true` flag. If *nothing* remains, you get `delivered:false`, `reason:"premium_required"`, `fallback:"upgrade"`.

### Close a Notification

```bash
curl -X POST http://TV:8081/api/notify \
  -H "X-API-Key: KEY" \
  -d '{"action": "CLOSE"}'
```

Closes the topmost notification. If notifications are stacked, the one underneath resumes.

**Targeted close with `notification_id`.** If you sent the original `DISPLAY` with a `notification_id`, you can close *that specific* notification — even if it's buried in the stack — by sending the same id:

```bash
curl -X POST http://TV:8081/api/notify \
  -H "X-API-Key: KEY" \
  -d '{"action": "CLOSE", "notification_id": "kitchen-timer"}'
```

A `CLOSE` **without** a `notification_id` clears the whole stack (the legacy behaviour). A `CLOSE` *with* a `notification_id` removes only the matching entry and leaves the rest untouched.

### Live-updating a notification

A plain `DISPLAY` **tears down the whole overlay stack and rebuilds it**. That is fine for one-shot alerts, but wrong for anything that refreshes on a timer — a countdown, a download percentage, a VPN's data counter, a sensor readout. Sent every few seconds, each refresh makes the overlay blink: it goes dark, replays its entry animation, and plays its sound again.

Pair `notification_id` with `update_in_place` to refresh it in place instead:

```bash
curl -X POST http://TV:8081/api/notify \
  -H "X-API-Key: KEY" \
  -d '{"action":"DISPLAY","notification_id":"kitchen-timer","update_in_place":true,
       "animationIn":"none","animationOut":"none","sound":"none",
       "elements":[{"type":"text","content":"04:32","style":{"left":70,"top":80,"width":25,"height":8}}]}'
```

peek-it builds the new window **on top of** the old one and only removes the old one once the new one has drawn its first frame — no empty frame, no flicker. The rest of the stack is left untouched (unlike a plain `DISPLAY`), and the display timer restarts from the new `duration`.

Rules and good practice:

- **`notification_id` is required.** Without it, `update_in_place` is ignored and the payload renders as a normal `DISPLAY`.
- **If no notification carries that id** (first send, or the previous one already expired), the payload is simply stacked — so send your first `DISPLAY` without `update_in_place`, then mark the refreshes.
- **Silence the refreshes** (`"sound":"none"`, no `tts`) and set `"animationIn":"none"`: only the first appearance should alert the user. peek-it forces `animationIn:none` on a replacement anyway.
- **Keep image URLs stable** across refreshes. peek-it loads images through Glide, which caches by URL: a URL that changes every time forces a reload, and the image flickers even though the window does not.
- A refresh that is not interactive (no focusable element) is rendered in a non-focusable window, so it never steals the D-pad from the app underneath.

This is what powers the [Bambu Lab print card](#20-bambu-lab-integration-lan-or-cloud) and the ongoing phone notifications relayed by peek-it-send.

### Save as Template

Add a `save_as` field to any `DISPLAY` payload to persist its `elements` as a reusable custom template — the notification renders first, then the template is written:

```json
{ "action": "DISPLAY", "save_as": "My Alert", "save_overwrite": true, "elements": [ ... ] }
```

- The `elements` are captured **before** any placeholder/Premium substitution, so the template keeps its `{{placeholders}}` and all original widgets. The notify envelope (`duration`, `sound`, `soundVolume`, `animationIn/Out`) is saved with it.
- `save_overwrite` defaults to `true` (same name overwrites). Set `false` to keep both — the new one gets a ` (2)` suffix.
- `save_as` **without** `elements` → `400 {"error":"save_as requires elements"}`.

On success the delivery response gains a `saved` block:

```json
{ "status": "ok", "delivered": true,
  "saved": { "id": "550e8400-...", "filename": "My Alert.json", "params": ["title"], "overwritten": false } }
```

A write failure never invalidates delivery — the `saved` block then carries an `"error"` instead (`free_limit_reached`, `write_failed`, or a validation error with an optional `index`). This is part of the [`template_write`](#14-service-status) feature; see also [Write a Custom Template](#write-a-custom-template).

### Display from Template

Instead of sending all elements in the payload, reference a saved template by its UUID:

```json
{
  "action": "DISPLAY",
  "duration": 8000,
  "template_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

The server loads the template's elements and uses them. If both `template_id` and `elements` are provided, `elements` takes priority (non-empty wins).

### Parameter Substitution

Templates can define **parameter placeholders** via `paramKey` and `actionParamKey` on elements. When you send a notification with `params`, the values are injected.

**Template element:**
```json
{
  "type": "text",
  "content": "Default title",
  "paramKey": "title",
  "style": { "left": 10, "top": 10, "width": 80, "height": 10, "size": 24 }
}
```

**Notification payload:**
```json
{
  "template_id": "...",
  "params": { "title": "Breaking News!" }
}
```

The text widget will display "Breaking News!" instead of "Default title".

You can also use **double-brace placeholders** `{{key}}` inside content strings — they will be replaced by the corresponding `params` value.

### Render to an Image

```
POST /api/render
```

Renders a card to a **PNG image without displaying it**. The body is exactly the `/api/notify` body — `elements`, or `template_id` + `params` — and goes through the same preparation (template resolution, `paramKey`, `{{placeholders}}`, Premium gating), then through the same widget engine as the overlay. The image is what the TV would show, even while the TV is asleep or playing protected content (where a screen capture comes back black).

Built for design tools and AI assistants: generate a card, look at the image, fix it, render again — then display it with `/api/notify` or keep it with [`POST /api/templates`](#write-a-custom-template). Feature-detect with `"render"` in [`GET /api/status`](#14-service-status) `features`.

```bash
curl -X POST "http://TV_IP:8081/api/render?crop=1&background=%23202020" \
  -H "Content-Type: application/json" -H "X-API-Key: YOUR_KEY" \
  -d '{"template_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "params": {"title": "Hello"}}' \
  -o card.png
```

**Query parameters** (all optional):

| Parameter | Default | Description |
|-----------|---------|-------------|
| `crop` | `0` | `1` = only the area covered by the elements (shadows included) plus `margin`; `0` = the whole screen |
| `margin` | `24` | Margin around the card when cropping, in screen pixels (0–400) |
| `scale` | `1` | Output scale, 0.1–1 (`0.5` gives a 960 × 540 image of a 1080p screen) |
| `background` | `transparent` | Under the card: `transparent` (PNG with alpha), `#RRGGBB` or `#AARRGGBB`; the `#` is optional (write `%23` in a URL) |
| `wait` | `3000` | Maximum wait for `image` widgets to load, in ms (0–10000) |
| `focus` | `1` | Draw the element that takes the focus on display (`directFocus`, else the first `focusable`) in its focused state |
| `pictures` | `1` | `0` = a gray frame takes the place of `image` and `circle` widgets loaded from an address (icons are still drawn). Comes with the `ai_card` flag |
| `format` | `png` | `png` = the image; `json` = the description below, with the PNG in base64 (`image`) |

**PNG response** — `200 image/png`, `Cache-Control: no-store`, with headers describing the image:

| Header | Example | Meaning |
|--------|---------|---------|
| `X-Render-Area` | `1224,30,662,458` | Area of the screen shown in the image: x, y, width, height in screen pixels |
| `X-Render-Screen` | `1920x1080` | Screen size the card was laid out on |
| `X-Render-Scale` | `1.000` | Applied scale |
| `X-Render-Framed` | `6:video` | Elements replaced by a frame (`index:type`, comma-separated) |
| `X-Render-Skipped` | `9:confetti` | Elements left out |
| `X-Render-Images` | `1/0` | Image widgets: total / still loading when the wait ran out |
| `X-Render-Overflow` | `2:text` | Elements whose text does not fit: cut off, or broken in the middle of a word. Comes with the `ai_card` flag |

**JSON response** (`format=json`):

```json
{
  "status": "ok", "format": "png", "width": 662, "height": 458,
  "screen": { "width": 1920, "height": 1080 },
  "area": { "x": 1224, "y": 30, "width": 662, "height": 458 },
  "scale": 1.0,
  "framed": [ { "index": 6, "type": "video" } ],
  "skipped": [ { "index": 9, "type": "confetti" } ],
  "images": { "total": 1, "pending": 0 },
  "overflow": [ { "index": 2, "type": "text", "lines": 3, "height": 54, "needed_height": 163, "clipped": true, "broken_word": false } ],
  "image": "iVBORw0KGgo..."
}
```

`overflow` is measured on the TV's own layout, with its fonts and density: `height` is the height of the element and `needed_height` the one its text would need, in screen pixels.

**Not rendered as-is:**
- `video`, `webview` (Home Assistant entity and chart widgets included) and `svg`: their content needs a window or a decoder, so a gray frame naming the type takes their place.
- `image` without an address yet (empty, or a `{{key}}` that received no value): a gray frame as well, so that its place can be seen.
- `confetti`: left out (full-screen animation).
- Element animations (`style.animation`): the image shows the card at rest.

Nothing appears on screen and no sound plays. One render runs at a time (drawing happens on the UI thread): a request that cannot start within 10 s gets `429 busy`.

**Errors** — body `{"status": "error", "error": "..."}`: `400` `invalid json`, `empty_elements`, `premium_required` or `invalid <parameter>`; `404` `template not found`; `413` payload over 1 MiB; `429` `busy`; `503` `render failed: timeout` or `renderer unavailable`.

### Button Callbacks

When a widget has an `action` field and the user presses it (via remote/D-pad), peek-it sends an HTTP POST to the `callback_url`:

```json
// POST to callback_url
{ "action": "the_action_string" }
```

This enables interactive notifications — buttons that trigger automations, Tasker tasks, or any HTTP endpoint.

### Rate Limiting

`/api/notify` is protected by a per-client-IP **token bucket**:

| Setting | Default | Description |
|---------|---------|-------------|
| Burst capacity | 20 requests | Max requests that can fire back-to-back |
| Refill rate | 10 req/s | Sustained throughput after the burst is exhausted |

`127.0.0.1` and `::1` are whitelisted — local scripts on the TV itself are never rate-limited.

When the bucket is empty:

```
HTTP 429 Too Many Requests
{ "error": "Rate limit: burst 20 req, sustained 10.0 req/s max" }
```

Bucket state is per-IP and persists for the lifetime of the service. The log file records every rate-limit hit.

### Payload Size Limit

`/api/notify` rejects requests with a JSON body larger than **1 MiB** (`MAX_NOTIFY_PAYLOAD_BYTES` in `PeekHttpServer`):

```
HTTP 413 Payload Too Large
{ "error": "Payload trop volumineux (max 1048576 octets)" }
```

This protects the parser against memory-bomb attacks. Keep templates lean — if you need lots of imagery, host it externally and reference URLs.

### Bonus payload field — `webhook_secret`

Any `POST /api/notify` payload may include a top-level string field:

```json
{ "action": "DISPLAY", "webhook_secret": "the-shared-secret", "elements": [...] }
```

If present, peek-it **silently extracts and persists** it as the HA webhook secret (see [HA Webhook Secret](#11-ha-webhook-secret-peek-it-ha-110)), then strips it from the payload before rendering. It is never logged. This is how peek-it-ha 1.1.0+ self-pairs on the first notification it sends.

---

## 2. Widget Types

Every notification is composed of **elements** — visual widgets positioned on screen. Each element has a `type`, optional `content`, and a `style` object controlling its appearance.

### text

Displays text content. Supports **Material Design Icons** (MDI) — prefix with `mdi:` to render an icon instead of text.

```json
{
  "type": "text",
  "content": "Hello World",
  "style": { "left": 10, "top": 10, "width": 80, "height": 10, "size": 24, "color": "#FFFFFF", "align": "center" }
}
```

**MDI icon example:**
```json
{
  "type": "text",
  "content": "mdi:weather-sunny",
  "style": { "left": 45, "top": 30, "width": 10, "height": 10, "size": 48, "color": "#FFD700" }
}
```

### image

Displays an image from a URL. Loaded via Glide (supports JPEG, PNG, GIF, WebP). Also supports MDI icons.

```json
{
  "type": "image",
  "content": "https://example.com/photo.jpg",
  "style": { "left": 10, "top": 10, "width": 20, "height": 30, "radius": 12 }
}
```

The picture is cut to the corners (`radius`, or one radius per corner) and the border is drawn on top of it. App versions up to 1.1 ignore both on a picture.

### circle

A circular image or MDI icon. Think profile pictures, status indicators. App versions up to 1.1 show the picture square.

```json
{
  "type": "circle",
  "content": "https://example.com/avatar.jpg",
  "style": { "left": 5, "top": 5, "width": 8, "height": 8 }
}
```

### video

> ⭐ **Premium widget.** On a non-unlocked device this element is stripped before rendering (see [Premium gating](#delivery-response)).

Plays an RTSP or HTTP video stream via ExoPlayer (Media3), composited on a **TextureView** so the background app stays visible. Audio is **disabled** by design — this is for surveillance cameras, live feeds, etc.

```json
{
  "type": "video",
  "content": "rtsp://192.168.1.50:554/stream1",
  "style": { "left": 0, "top": 0, "width": 50, "height": 50 }
}
```

- **RTSP:** Transport is forced to **TCP** (`setForceUseRtpTcp(true)`) — this is what makes auth-protected cameras (Reolink & co.) negotiate correctly instead of crashing on a UDP `SETUP 401`.
- **Snapshot caching:** The last rendered frame is captured (`TextureView.getBitmap()`) and re-shown instantly on the next open while the live stream re-negotiates (~3-4 s).
- **Crash safety:** A guard neutralises any crash whose stack crosses the Media3 RTSP package, so one misbehaving camera can't kill the overlay.
- **Rounded corners:** `radius` applies to `video`, `webview` and `svg`, the same for the four corners, and so do the border and the focus outline. App versions up to 1.1 ignore them.

### webview

> ⭐ **Premium widget.** On a non-unlocked device this element is stripped before rendering (see [Premium gating](#delivery-response)).

Embeds a full web page. JavaScript is enabled, but permissions (camera, mic, location) are **denied** for security.

```json
{
  "type": "webview",
  "content": "https://example.com/dashboard",
  "style": { "left": 0, "top": 0, "width": 100, "height": 100 }
}
```

- **URL whitelist:** `https://` is accepted for any host; `http://` is restricted to local/private networks (`localhost`, `127.x`, `10.x`, `192.168.x`, `172.16–31.x`). Inline credentials (`user:pass@host`) are rejected.
- **Ready signal:** The page can call `PeekBridge.notifyReady()` to tell peek-it the content is loaded. If not called, a 2-second timeout is used.
- **Transparent background:** WebView background is transparent by default
- **User-Agent:** Appended with `PeekIt-Viewer/1.0`

### svg

Displays an SVG image via WebView. The SVG must be uploaded first via `/api/svg/upload`.

```json
{
  "type": "svg",
  "content": "/api/svg/serve?name=my_icon.svg",
  "style": { "left": 10, "top": 10, "width": 10, "height": 10 }
}
```

### rect / ellipse / hexagon

Shape primitives. Use them for backgrounds, decorative elements, or layout building blocks.

```json
{
  "type": "rect",
  "style": { "left": 5, "top": 5, "width": 90, "height": 90, "bgColor": "#CC1a1a2e", "radius": 16, "borderWidth": 2, "borderColor": "#42A5F5" }
}
```

| Type | Shape |
|------|-------|
| `rect` / `box` | Rectangle (with optional corner radius) |
| `ellipse` | Oval |
| `hexagon` | Custom hexagon path |

### line / arrow

Drawing primitives for separators, decorative lines, or flow indicators. The stroke runs **horizontally through the middle of the box**, from its left edge to its right edge; an `arrow` ends with a filled head.

```json
{
  "type": "line",
  "style": { "left": 10, "top": 50, "width": 80, "height": 0.5, "bgColor": "#42A5F5", "borderWidth": 2 }
}
```

| Style | Description |
|-------|-------------|
| `bgColor` | Stroke color, as the Designer sets it. Used when present and not fully transparent. |
| `color` | Stroke color when `bgColor` is absent, transparent or unreadable (default `#FFFFFF`). |
| `borderWidth` | Stroke thickness in pixels (minimum 2). |

> Up to the version that introduced the [`render`](#render-to-an-image) feature, the TV drew lines with `color` only, so a line colored in the Designer came out white. A payload that sets only `color` renders as before.

### button

An interactive, focusable widget. Automatically receives focus styling and responds to D-pad/remote input.

```json
{
  "type": "button",
  "content": "Click Me",
  "action": "do_something",
  "focusable": true,
  "style": {
    "left": 40, "top": 80, "width": 20, "height": 8,
    "bgColor": "#4CAF50", "color": "#FFFFFF", "size": 18, "radius": 8,
    "focusBgColor": "#66BB6A", "focusColor": "#FFFFFF"
  }
}
```

When pressed, sends `{"action": "do_something"}` to the `callback_url`.

While selected, the button takes the background `focusBgColor` and an outline in `focusColor`; its text keeps `color`. **Always give `focusBgColor`**: without it, the background becomes transparent as soon as the button is selected.

### menu

A full TV sidebar / overlay menu with D-pad navigation. See [Menu Widget](#12-menu-widget-tv-overlay) for details.

### confetti

A full-screen particle animation (Konfetti library). Non-focusable, captures neither D-pad nor touch, and ignores `style` geometry — it simply draws over the overlay and self-terminates.

```json
{
  "type": "confetti",
  "preset": "festive",
  "colors": ["#FCE18A", "#FF726D", "#F4306D"]
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `preset` | string | `"festive"` | `festive` (dual upward burst from the bottom corners) or `parade` (continuous left+right side streams) |
| `colors` | array | *festive palette* | Optional hex palette; omitted → default festive colors |

### bar

A **progress bar**. The 0–100 value comes from `content` (so it accepts `{{placeholders}}` for live Home Assistant values — battery, volume, charge…). Drawn natively on a Canvas; not focusable.

```json
{
  "type": "bar",
  "content": "64",
  "style": { "left": 20, "top": 40, "width": 50, "height": 6, "color": "#0F62FE", "bgColor": "#393939", "radius": 8, "barOrientation": "horizontal" }
}
```

| Field / Style | Type | Default | Description |
|---------------|------|---------|-------------|
| `content` | string | `""` | Value 0–100 (`"64"`, `"64%"`, or a `{{placeholder}}`). Clamped to 0–100. |
| `style.color` | string | `"#FFFFFF"` | Fill color |
| `style.bgColor` | string | `"#393939"` | Track color. Absent → `#393939`; `"#00000000"` or `"transparent"` → no track |
| `style.radius` | integer | `0` | Rounded ends (dp) |
| `style.borderWidth` / `borderColor` | — | — | Optional border |
| `style.barOrientation` | string | `"horizontal"` | `"horizontal"` (fills left→right) or `"vertical"` (fills bottom→top) |

### gauge

A **circular gauge** (progress arc). Same value model as `bar`: 0–100 via `content` (placeholders supported). Drawn natively on a Canvas; not focusable.

```json
{
  "type": "gauge",
  "content": "72",
  "style": { "left": 20, "top": 28, "width": 14, "height": 24, "color": "#0F62FE", "bgColor": "#393939", "borderWidth": 16, "size": 40, "gaugeShape": "ring", "gaugeShowValue": true }
}
```

| Field / Style | Type | Default | Description |
|---------------|------|---------|-------------|
| `content` | string | `""` | Value 0–100 (placeholders supported). Clamped to 0–100. |
| `style.color` | string | `"#FFFFFF"` | Arc fill + centered text color |
| `style.bgColor` | string | `"#393939"` | Track arc color. Absent → `#393939`; `"#00000000"` or `"transparent"` → no track |
| `style.borderWidth` | integer | `0` | Ring thickness in **pixels** (`0` = auto ≈ 12% of the smaller side) |
| `style.size` | integer | auto | Centered value text size in **pixels**. Absent or `0` = auto, 28% of the smaller side (recommended: it follows the gauge size) |
| `style.gaugeShape` | string | `"ring"` | `"ring"` (full 360°, starts at top) or `"arc"` (270°, gap at the bottom) |
| `style.gaugeShowValue` | boolean | `true` | Show `"NN%"` text in the center |

> **Tip:** make the box roughly square in pixels (e.g. `width: 14, height: 24` on a 16:9 screen) so the gauge stays circular.

---

## 3. Widget Style Reference

All style values are set in the `style` object of each element.

### Position & Size

All positions and sizes are **percentages of the screen** (0-100).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `left` | float | `0` | Horizontal position (% of screen width) |
| `top` | float | `0` | Vertical position (% of screen height) |
| `width` | float | `10` | Width (% of screen width) |
| `height` | float | `10` | Height (% of screen height) |
| `angle` | float | `0` | Rotation in degrees |
| `scaleX` | float | `1.0` | Horizontal scale factor |
| `scaleY` | float | `1.0` | Vertical scale factor |

**Example:** A widget at `left: 50, top: 50` is centered on screen. A widget with `width: 100, height: 100` covers the entire screen.

### Colors & Appearance

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | string | `"#FFFFFF"` | Text / foreground color |
| `bgColor` | string | `"#00000000"` | Background color (supports alpha: `#AARRGGBB`) |
| `opacity` | float | `1.0` | Overall opacity (0.0 = invisible, 1.0 = opaque) |
| `radius` | integer | `0` | Corner radius in dp (all four corners) |
| `radiusTL` | integer | `-1` | Top-left corner radius (dp). `-1` = fall back to `radius` |
| `radiusTR` | integer | `-1` | Top-right corner radius (dp). `-1` = fall back to `radius` |
| `radiusBR` | integer | `-1` | Bottom-right corner radius (dp). `-1` = fall back to `radius` |
| `radiusBL` | integer | `-1` | Bottom-left corner radius (dp). `-1` = fall back to `radius` |
| `borderWidth` | integer | `0` | Border width in **pixels** |
| `borderColor` | string | `"#00000000"` | Border color |

**Alpha channel tip:** Use 2-digit hex prefix for transparency: `#CC000000` = 80% opaque black, `#00000000` = fully transparent.

> ⚠️ **8-digit colors and the Designer.** The TV reads them as `#AARRGGBB` (Android), but the Designer, like CSS, reads `#RRGGBBAA`: the same value gives two different colors (`#E040FB22` is a pale violet in the Designer and a bright green on the TV). For a card edited in the Designer, write `#RRGGBB` and use the element's `opacity` — the official templates do.

**CSS notations:** every color field also accepts `rgb(r,g,b)`, `rgba(r,g,b,a)` (`a` from 0 to 1, or a percentage) and the short `#RGB`. `rgba()` reads the same way on the TV and in the Designer. Any other notation is ignored and the property falls back to its default. App versions without the `render` flag in `features[]` only read `#RRGGBB` and `#AARRGGBB`.

**Per-corner radius:** set any of `radiusTL/TR/BR/BL` to round corners independently (e.g. a speech-bubble or a one-sided card). Any corner left at `-1` uses the global `radius`. Applies to `box`/`rect`/`circle`/`button`/`text` backgrounds and to pictures (`image`).

### Gradients

A widget background can be a **gradient** instead of a solid `bgColor`. Set `gradientColors` with **2 or more** hex colors to enable it (fewer than 2 → solid `bgColor`, unchanged). Applies to shapes with a background (`box`/`rect`/`ellipse`/`circle`/`button`/`text`).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `gradientColors` | array | *(none)* | ≥ 2 hex colors, e.g. `["#0F62FE", "#161616"]`. Replaces `bgColor` when present. |
| `gradientType` | string | `"linear"` | `"linear"`, `"radial"` (from the center to the corners), or `"sweep"`. App versions up to 1.1 only show the last color of a radial gradient |
| `gradientAngle` | integer | `0` | Linear only — rounded to the nearest 45°. `0` = left→right, `90` = bottom→top. |

```json
{
  "type": "box",
  "style": { "left": 20, "top": 30, "width": 50, "height": 20, "gradientColors": ["#0F62FE", "#161616"], "gradientType": "linear", "gradientAngle": 90, "radiusTL": 16, "radiusBR": 16 }
}
```

### Typography

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `size` | integer | `20` | Font size in sp |
| `font` | string | `"Roboto"` | Font family name |
| `weight` | string | `"normal"` | `"normal"` or `"bold"` (`text` and `button`). App versions without the `render` flag in `features[]` ignore it: use `"font": "sans-serif-medium"` there |
| `align` | string | `"center"` | `"left"`, `"center"`, or `"right"` |

### Focus States

For interactive widgets (buttons, focusable elements):

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `focusable` | boolean | `false` | Can receive D-pad focus |
| `directFocus` | boolean | `false` | Grab focus immediately on display |
| `focusColor` | string | `"#FFFFFF"` | Color of the outline (6 px) drawn around the element when focused. The text keeps `color` |
| `focusBgColor` | string | `"#00000000"` | Background color when focused. Absent = transparent, whatever `bgColor` is |

### Shadows

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `shadowColor` | string | `"#000000"` | Shadow color |
| `shadowOpacity` | float | `0.5` | Shadow opacity |
| `shadowBlur` | integer | `0` | Shadow blur radius (dp) |
| `shadowOffsetX` | float | `0` | Horizontal offset (dp) |
| `shadowOffsetY` | float | `4` | Vertical offset (dp) |

The shadow follows the **shape of the background** of an element that has a visible one (fill, gradient or border): rounded rectangle, oval or hexagon. Otherwise it follows the **pixels** actually drawn — the letters of a text without background, an icon, a gauge ring, a bar, a line, an image — like CSS `filter: drop-shadow`, rotation, scale and opacity included. `video`, `webview` and `svg` keep a frame-shaped shadow.

### Animations

Per-widget animations:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `animation` | string | `""` | `"spin"`, `"pulse"`, `"bounce"`, `"zoom"`, `"shake"`, or `""` (none) |
| `animationSpeed` | float | `2.0` | Duration of one animation cycle (seconds) |
| `animationEasing` | string | `""` | Velocity curve — see below. `""` = default (spin → linear, others → ease) |
| `animationLoop` | boolean | `true` | `true` = loop forever, `false` = play once |

| Animation | Property animated | Effect |
|-----------|-------------------|--------|
| `spin` | rotation | Continuous 360° rotation |
| `pulse` | alpha | Fade between 30% and 100% opacity |
| `bounce` | translationY | Vertical bounce (-20px) |
| `zoom` | scaleX/scaleY | Scale pulse (1.0 → 1.2 → 1.0) |
| `shake` | translationX | Quick horizontal shake |

**Easing** controls *how* the value moves over time (the velocity curve), independent of the animation type:

| `animationEasing` | Curve |
|-------------------|-------|
| `""` *(default)* | `spin` → linear, all others → ease |
| `linear` | Constant speed (best for `spin`) |
| `ease` | Slow → fast → slow (smooth, natural) |
| `ease_in` | Starts slow, accelerates |
| `ease_out` | Starts fast, decelerates |
| `bounce` | Bounces at the end like a ball |
| `overshoot` | Overshoots the target, then settles back |
| `anticipate` | Pulls back slightly before moving forward |

> `overshoot` / `anticipate` / `bounce` are most striking on a one-shot emphasis — set `animationLoop: false`. Keep `spin` on `linear` so the rotation has no jerk per cycle.

---

## 4. Animations (In/Out)

Entry and exit animations for the entire notification overlay.

| Value | Entry Effect | Exit Effect |
|-------|-------------|-------------|
| `fade` | Opacity 0 to 1 | Opacity 1 to 0 |
| `slide_right` | Slide in from right (+500px) | Slide out to right |
| `slide_left` | Slide in from left (-500px) | Slide out to left |
| `slide_bottom` | Slide in from bottom (+500px) | Slide out to bottom |
| `slide_top` | Slide in from top (-500px) | Slide out to top |
| `pop` | Scale from 0.8 to 1.0 | Scale from 1.0 to 0.8 |
| `none` | Instant (no animation) | Instant |

**Timing:**
- Entry: 400ms with decelerate interpolation
- Exit: 300ms with accelerate interpolation

---

## 5. Sound

### Sound in Notifications

Add sound to any notification via the payload:

```json
{
  "action": "DISPLAY",
  "sound": "01_notify.wav",
  "soundVolume": 0.8,
  "elements": [...]
}
```

| Value | Behavior |
|-------|----------|
| `"01_notify.wav"` | Play this specific sound file |
| `"none"` | Silent (no sound, overrides default) |
| *omitted* | Use the TV's default sound setting |

### List Sounds

```
GET /api/sounds/list
```

**Response:**
```json
{
  "official": ["01_notify.wav", "02_alert.mp3", "03_chime.ogg", ...],
  "custom": ["my_sound.mp3", "doorbell.wav"]
}
```

Official sounds ship with the app (read-only). Custom sounds are user-uploaded.

### Upload Custom Sound

```
POST /api/sounds/upload
```

```json
{
  "name": "doorbell.mp3",
  "data": "base64_encoded_file_content"
}
```

| Constraint | Value |
|------------|-------|
| Max size | 2 MB |
| Allowed formats | `.mp3`, `.ogg`, `.wav` |

### Delete Custom Sound

```
POST /api/sounds/delete
```

```json
{ "name": "doorbell.mp3" }
```

Only custom sounds can be deleted. Official sounds are read-only.

### Preview a Sound

```
GET /api/sounds/serve?name=01_notify.wav
```

Returns the audio file with the appropriate MIME type (`audio/mpeg`, `audio/ogg`, `audio/wav`).

### Default Sound Config

```
GET /api/config/sound
```

```json
{
  "enabled": true,
  "sound": "08-notify.mp3",
  "volume": 1.0
}
```

```
POST /api/config/sound
```

Same JSON body to update. This is the sound played when a notification doesn't specify one.

---

## 6. Text-to-Speech (TTS)

Make your TV talk. Because why not.

### Speak Text

```
POST /api/tts
```

```json
{
  "text": "Dinner is ready!",
  "lang": "en",
  "speed": 1.25,
  "pitch": 1.0,
  "volume": 1.0
}
```

| Parameter | Type | Default | Range | Description |
|-----------|------|---------|-------|-------------|
| `text` | string | *required* | — | Text to speak |
| `lang` | string | `"fr-FR"` | Any locale | Language code (`"en"`, `"fr"`, `"de"`, `"en-US"`, etc.) |
| `speed` | float | `1.0` | 0.5 — 2.0 | Speech rate. **1.25 recommended** (good balance) |
| `pitch` | float | `1.0` | 0.5 — 2.0 | Voice pitch |
| `volume` | float | `1.0` | 0.0 — 1.0 | Volume level |

### Stop TTS

```
POST /api/tts/stop
```

Immediately stops any ongoing speech.

### TTS in Notifications

You can combine TTS with a visual notification. The TV speaks while displaying:

```json
{
  "action": "DISPLAY",
  "duration": 10000,
  "tts": "You have a new message from Mom",
  "ttsLang": "en",
  "ttsSpeed": 1.25,
  "elements": [
    { "type": "text", "content": "mdi:message", "style": { "left": 45, "top": 40, "width": 10, "height": 10, "size": 60, "color": "#4CAF50" } }
  ]
}
```

---

## 7. Voice Assistant (HA Assist)

peek-it embeds a full Home Assistant Assist client — voice or text. The TV listens on its microphone (or accepts a text prompt over HTTP), pipes the audio through the configured HA Assist pipeline, displays the streaming transcript in an animated overlay, and speaks the response back via TTS.

All endpoints require `X-API-Key`. Make sure the HA token is set first (`POST /api/config/token`).

### Start a Session

```
POST /api/assist
```

```json
{ "mode": "voice" }
```

```json
{ "mode": "text", "text": "Turn off the kitchen light" }
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | string | `"voice"` | `"voice"` opens the mic; `"text"` sends `text` directly to the pipeline |
| `text` | string | — | Required when `mode = "text"` |

**Response:** `{"status": "ok"}`

The chat overlay (bubble strip + animated mic orb) appears automatically while the session runs.

### Stop the Current Session

```
POST /api/assist/stop
```

Aborts any in-flight Assist exchange (mic, pipeline, TTS). Always returns `{"status": "ok"}`.

### Reset the Conversation Context

```
POST /api/assist/reset
```

Clears the `conversation_id` so the next call starts a fresh thread (HA loses the multi-turn memory). Useful when the assistant gets confused.

### List Available Pipelines

```
GET /api/assist/pipelines
```

Returns the list of HA Assist pipelines configured on the server. The call blocks for up to **15 seconds** waiting for the WebSocket response.

**Response:**

```json
[
  { "id": "01H...", "name": "Home Assistant" },
  { "id": "01J...", "name": "OpenAI GPT-4o" }
]
```

On timeout: `{"error": "timeout"}`. On HA error: `{"error": "..."}`.

### Assist Config

```
GET /api/config/assist
POST /api/config/assist
```

Stored fields include the selected `pipeline_id`, language, TTS engine, and voice. The exact schema is forwarded as-is to `VoiceAssistantManager` — send the same JSON you got from `GET` with the fields you want to change.

---

## 8. Templates

Templates are saved notification layouts that can be reused and triggered by ID.

### Template Types

| Type | Location | Writable | Description |
|------|----------|----------|-------------|
| `official` | Built-in + overrides | Admin mode only | Shipped with the app, can be overridden |
| `draft` | User storage | Yes | Work in progress |
| `custom` | User storage | Yes | Finished user templates |

### List Templates

```
GET /api/templates/list
```

**Response:**
```json
{
  "official": [
    { "filename": "Welcome.json", "id": "a1b2c3d4-...", "params": ["title", "message"] },
    { "filename": "Alert.json", "id": "e5f6g7h8-..." }
  ],
  "draft": [
    { "filename": "WIP_Layout.json", "id": "..." }
  ],
  "custom": [
    { "filename": "My_Notif.json", "id": "...", "params": ["name"] }
  ]
}
```

The `params` array lists all parameter placeholders (`paramKey` / `actionParamKey`) found in the template's elements.

### Load a Template

```
GET /api/templates/load?type=custom&name=My_Notif.json
```

Returns the raw JSON content of the template, and its [version](#template-versions) in the `X-Template-Version` header.

### Template Versions

The user in the Designer, Claude and Home Assistant may all rewrite the same template. So that your client does not overwrite their work, each template has a **version**: an opaque string that changes whenever its content does.

| Where to read it | |
|---|---|
| `GET /api/templates/load` | `X-Template-Version` response header |
| `GET /api/templates/{id}` | `version` |
| `POST /api/templates`, `/api/templates/save`, `/api/templates/move` | `version` in the answer: the one just written |

Send back the version you read as `if_version` in `POST /api/templates` or `POST /api/templates/save`. If the template has been rewritten since, nothing is saved and the answer is `409`:

```json
{ "error": "changed", "version": "<current version>" }
```

Read the template again, then decide. A template deleted in the meantime is simply written again. Without `if_version`, the template is replaced whatever its version. App versions up to 1.1 send no version and ignore `if_version`.

### Write a Custom Template

> Part of the **`template_write`** feature (advertised in [`GET /api/status`](#14-service-status) → `features`). This is the HA-friendly CRUD surface for custom templates — no Designer round-trip needed.

**Create / overwrite** a custom template:

```
POST /api/templates
```

```json
{
  "name": "My Alert",
  "elements": [ { "type": "text", "content": "{{title}}", "style": { "left": 10, "top": 10, "width": 80, "height": 10 } } ],
  "params": { "title": "Default title" },
  "overwrite": true
}
```

**Response:**
```json
{ "status": "ok", "id": "550e8400-e29b-41d4-a716-446655440000",
  "filename": "My Alert.json", "version": "9b2f0c1e-...", "params": ["title"], "overwritten": false }
```

- **Validation:** `elements` must be non-empty (`400`); every element needs a known `type` + a `style` (`400 {"error":"invalid element","index":N}`); `left/top/width/height` are clamped to `0..100`; a body over **64 KB** → `413`.
- **Atomic write** (temp file + rename) into the Designer's custom folder.
- `id` is a generated UUID v4, **preserved** when you overwrite the same name.
- Overwriting replaces the whole template, its duration, animations, sound and default values included. With `"keep_settings": true`, only the card is replaced: what the request does not give stays as it was, except the default values of keys the card no longer uses. Comes with the `mcp` flag.
- `{{placeholders}}` in element content are auto-detected and returned as `params`.
- With `"if_version"`, a template that someone else has rewritten since you read it is left alone: see [Template Versions](#template-versions).
- **Free version limit:** without Premium, the TV keeps up to **3** custom templates. A new one beyond that is refused with `403 {"error":"free_limit_reached","limit":3}`. Overwriting an existing template always works, and drafts are unlimited.

**Load** a custom template by id:

```
GET /api/templates/{id}
```

```json
{ "id": "550e8400-...", "filename": "My Alert.json", "version": "9b2f0c1e-...", "elements": [ ... ], "params": ["title"] }
```

Returns `404` if the id is unknown.

**Delete** a custom template by id:

```
DELETE /api/templates/{id}
```

```json
{ "status": "ok", "deleted": "550e8400-..." }
```

Returns `404` if the id is unknown.

> The classic `POST /api/templates/save` / `delete` / `rename` / `move` endpoints below are the **Designer-oriented** API (by `type` + `name`). The `{id}`-based CRUD above is the **HA-oriented** one and only targets the custom folder.

### Save a Template

```
POST /api/templates/save
```

```json
{
  "type": "custom",
  "name": "My_Notif.json",
  "content": {
    "id": "unique-uuid",
    "name": "My Notification",
    "elements": [...]
  }
}
```

Returns `{"status":"saved","id":"unique-uuid","version":"..."}`. Saving to `official` type requires [Admin Mode](#admin-mode) to be enabled. A new `custom` template counts towards the [free version limit](#write-a-custom-template).

- **Name already taken:** the template that has this `name` in this folder is overwritten. Add `"overwrite": false` to be refused instead, with `409 {"error":"exists","id":"<id of that template>"}`.
- **One id, one custom template:** an overwritten custom template keeps its own id, so menus and automations still find it. A new one gets a fresh id if another custom template already uses the id you sent. The `id` in the answer is the one the template really carries. The id of an official template is allowed: your copy then takes its place.
- **Rewritten by someone else:** add `"if_version"` to be refused instead of overwriting it. See [Template Versions](#template-versions).

### Delete a Template

```
POST /api/templates/delete
```

```json
{ "type": "custom", "name": "My_Notif.json" }
```

### Rename a Template

```
POST /api/templates/rename
```

```json
{ "type": "custom", "oldName": "My_Notif.json", "newName": "Better_Name.json" }
```

### Move a Template

```
POST /api/templates/move
```

```json
{ "fromType": "draft", "toType": "custom", "name": "Finished_Layout.json" }
```

Returns `{"status":"moved","id":"unique-uuid","version":"..."}`. Names and ids follow the same rules as [Save a Template](#save-a-template): add `"overwrite": false` to be refused (`409 exists`, nothing moves) when the destination folder already has a template of this name. A draft moved to `custom` counts towards the [free version limit](#write-a-custom-template): if it is refused (`403 free_limit_reached`), it stays in the drafts.

### Export All (ZIP)

```
GET /api/templates/export-zip
```

Returns a ZIP file containing all draft and custom templates.

### Import from ZIP

```
POST /api/templates/import-zip
```

Multipart form upload. Templates are **merged by ID** — if a template with the same ID exists, it's overwritten, even if it was renamed or moved since the export. A template with another ID is never overwritten: if its file name is already taken, the imported one is saved as `Name (2).json`.

```json
{ "status": "imported", "count": 2, "refused": ["Third.json"], "limit": 3 }
```

`count` is the number of templates really saved. `refused` names the custom templates set aside by the [free version limit](#write-a-custom-template); it is empty otherwise, and `limit` is then absent.

---

## 9. SVG Management

Upload and serve custom SVG files for use in notifications.

**Upload:**
```
POST /api/svg/upload
```
```json
{ "name": "my_icon.svg", "content": "<svg xmlns='http://www.w3.org/2000/svg'>...</svg>" }
```

**List:**
```
GET /api/svg/list
```

**Serve:**
```
GET /api/svg/serve?name=my_icon.svg
```

**Use in a notification:**
```json
{ "type": "svg", "content": "/api/svg/serve?name=my_icon.svg", "style": { "left": 10, "top": 10, "width": 10, "height": 10 } }
```

---

## 10. Home Assistant Integration

peek-it has deep Home Assistant integration — real-time entity widgets, history charts, camera snapshots, and entity toggles in menus.

### HA Configuration

Before using HA features, configure the token:

```
POST /api/config/token
```
```json
{ "token": "eyJ0eXAiOiJKV1QiLCJhbGci..." }
```

The HA IP is auto-detected from the first notification payload's `ha_ip` field, or from the token configuration.

**Check current token:**
```
GET /api/config/token
```
```json
{ "token": "exists", "masked": "eyJ***..." }
```

### Entity Widget (Real-time)

Embed a live Home Assistant entity state as a widget inside a notification.

```
GET /api/ha/entity?entity_id=light.salon&mode=ws&map=on:#4CAF50,off:#F44336&display=both&icon=mdi:lightbulb&label=Living Room
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `entity_id` | *required* | HA entity ID |
| `mode` | `ws` | `ws` (WebSocket real-time) or `poll` (REST polling) |
| `map` | — | State-to-color mapping: `on:#4CAF50,off:#F44336,unavailable:#9E9E9E` |
| `display` | `both` | `both` (icon + text), `color` (icon only), `text` (text only) |
| `icon` | — | MDI icon name (e.g. `mdi:lightbulb`) |
| `label` | — | Custom label text |

**Poll mode** (for generic REST endpoints):

| Parameter | Default | Description |
|-----------|---------|-------------|
| `url` | *required* | Full URL to poll |
| `interval` | `10` | Polling interval in seconds |
| `path` | — | JSONPath to extract value from response |

Returns an HTML page — use it as a `webview` widget content URL.

### Entity Info

```
GET /api/ha/entity-info?entity_id=light.salon
```

```json
{
  "entity_id": "light.salon",
  "state": "on",
  "friendly_name": "Living Room Light",
  "icon": "mdi:lightbulb",
  "unit_of_measurement": null
}
```

### Entity List

```
GET /api/ha/entities
```

Every Home Assistant entity, with its name and present state, without its other attributes. Feature-detect: `404` on older versions.

```json
{"ok": true, "entities": [{"entity_id": "sensor.pool", "friendly_name": "Pool", "state": "27.5", "unit_of_measurement": "°C"}]}
```

Otherwise `{"ok": false, "reason": "not_configured" | "unauthorized" | "http_<code>" | "unreachable"}`. The first call can take a few seconds on a large home.

### Entity Element

`ha_entity` elements, as the Designer saves them, are accepted directly in `elements` by `/api/notify`, `/api/render` and `POST /api/templates` (**Premium**: the TV shows them in a web view).

```json
{"type": "ha_entity", "haMode": "ws", "haEntityId": "sensor.pool", "haDisplay": "text", "haFontSize": 36,
 "haTextColor": "#F4F4F4", "haAlign": "left", "haDecimals": "1",
 "style": {"left": 5, "top": 5, "width": 20, "height": 8}}
```

`haDisplay`: `text`, `color` (icon alone) or `both`. `haAlign`: `left`, `right`, centered by default. `haDecimals`: `"0"` to `"6"` rounds a number; without it, the raw state is shown. On the `/api/ha/entity` page, these are `align` and `decimals`.

### Entity History

```
GET /api/ha/history?entity_id=sensor.temperature&period=24h
```

| Period | Description |
|--------|-------------|
| `1h` | Last hour |
| `6h` | Last 6 hours |
| `24h` | Last 24 hours |
| `3d` | Last 3 days |
| `7d` | Last 7 days |
| `30d` | Last 30 days |

Returns HA history format (JSON array). Results are **cached** for performance.

### Chart Widget

Generate a beautiful pure CSS/SVG chart of entity history. No JavaScript library needed — it's all server-rendered.

```
GET /api/ha/chart?entity_id=sensor.temperature&period=24h&chart_type=area&color=%232196F3&title=Temperature&unit=%C2%B0C
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `entity_id` | *required* | HA entity ID |
| `period` | `24h` | History period (see above) |
| `chart_type` | `area` | `area`, `line`, or `bar` |
| `color` | `#2196F3` | Chart color |
| `title` | — | Chart title |
| `unit` | — | Unit label (e.g. `°C`) |
| `stroke` | `3` | Line width (px) |
| `smooth` | `true` | Smooth curves |
| `fill` | `true` | Fill area under line |
| `grid` | `true` | Show grid lines |
| `refresh` | `0` | Auto-refresh interval (seconds, 0 = off) |
| `min` / `max` | — | Y-axis bounds |
| `bg` | `#1a1a2e` | Background color |
| `bg_opacity` | `100` | Background opacity (0-100%) |
| `fit` | `false` | `true`: the chart takes the exact size of its frame, with scales in sp and round numbers. Otherwise it is an 800×400 drawing scaled to fit |
| `axis_font` | `14` | Size of the scales (sp with `fit`) |
| `y_decimals` | `1` | Smallest step of the scale: `1`, `0.1` or `0.01` |

With `fit`, `bar` shows the highest value of each hour, or of each day from `7d`: right for a daily total.
A history is read again from Home Assistant after 5 minutes; if it does not answer, the last one is shown.

`GET /api/ha/chart/svg` takes the same parameters plus `w` and `h` (dp) and returns the `fit` drawing alone, as SVG.

In `elements`, the Designer writes this widget as `ha_chart` (`haChartEntityId`, `haChartPeriod`, `haChartType`, `haChartColor`, `haChartFit`…), accepted directly like [`ha_entity`](#entity-element) (**Premium**).

Returns an HTML page — use it as a `webview` widget content URL in your notification.

### Camera Snapshot

```
GET /api/camera/snapshot?entity_id=camera.front_door
```

Returns a **JPEG image** of the camera's latest snapshot. Cached for performance.

Use it as the `content` of an `image` widget:

```json
{
  "type": "image",
  "content": "http://TV_IP:8081/api/camera/snapshot?entity_id=camera.front_door",
  "style": { "left": 0, "top": 0, "width": 50, "height": 50 }
}
```

### Camera Probe (Designer)

```
GET /api/camera/probe?url=rtsp://user:pass@192.168.1.50:554/stream1
```

Validates a camera stream and returns its **native dimensions** — used by the Designer to size a `video` widget to the real aspect ratio. Accepts an `rtsp://` / `rtsps://` URL or an `http(s)://` JPEG snapshot URL. Auth: `X-API-Key`.

**Success:**
```json
{ "ok": true, "width": 2560, "height": 1440, "par": 1.0, "source": "rtsp_probe" }
```

| `source` | How it was resolved |
|----------|---------------------|
| `ha_snapshot` | URL maps to an HA camera entity → snapshot dimensions **+ a base64 `image` thumbnail** (instant) |
| `rtsp_probe` | Raw RTSP → headless probe, dimensions only (TCP forced) |
| `http_image` | HTTP(S) JPEG → decoded dimensions |

**Failure** (always HTTP 200):
```json
{ "ok": false, "reason": "no_video" }
```

Reasons include `bad_url` and `no_video`. The probe is **single-flight** (one RTSP probe at a time) with an 8 s hard timeout.

---

## 11. HA Webhook Secret (peek-it-ha 1.1.0+)

When `peek-it-ha` 1.1.0+ is paired with the TV, it signs the **debug webhook** it expects from peek-it with a shared secret. peek-it includes that secret in the `X-Peek-Secret` header on every webhook POST. The secret is stored in `PeekSecure` (EncryptedSharedPreferences).

There are **two ways** to set the secret:

1. **Automatic** — the next `POST /api/notify` payload from peek-it-ha includes a [`webhook_secret`](#bonus-payload-field--webhook_secret) field; peek-it extracts and persists it, then strips it from the in-memory payload before rendering. No action needed.
2. **Manual** — use the endpoints below (useful when pairing a peek-it-ha < 1.1 retroactively, or when rotating the secret).

### Get the Current Secret (masked)

```
GET /api/config/ha-webhook-secret
```

```json
{ "secret": "exists", "masked": "abc***xyz" }
```

Or `{ "secret": "", "masked": "" }` if unset.

### Set / Rotate the Secret

```
POST /api/config/ha-webhook-secret
```

```json
{ "secret": "your-shared-secret" }
```

**Response:** `{ "status": "saved" }`

> When the secret is unset, peek-it skips the `X-Peek-Secret` header and the HA webhook returns 401. peek-it logs one WARN per minute (throttled) to avoid flooding the log. Use the GET endpoint to confirm pairing.

---

## 12. Menu Widget (TV Overlay)

The `menu` widget type renders a menu navigable with a TV remote (D-pad). Since the IBM Carbon redesign it defaults to a **left-edge, full-height sidebar** (TiviMate style), but it can also be a free-floating box. Think Android TV settings menu, but for your automations.

### Anchoring (`anchor`)

| Value | Behaviour |
|-------|-----------|
| `"sidebar"` *(default)* | Left-edge, full-height sidebar. Ignores `style.left/top/width/height`. Right divider, no rounded corners. A **missing** `anchor` = sidebar (backward-compatible). |
| `"free"` | Floating box that honours `style.left/top/width/height`, with `cornerRadius` rounded corners and a full border. |

### Menu Structure

The `content` field of a `menu` element contains a JSON string (yes, JSON inside JSON — we heard you like JSON):

```json
{
  "type": "menu",
  "content": "{\"title\":\"My Menu\", \"items\":[...]}",
  "style": { "left": 0, "top": 0, "width": 100, "height": 100 }
}
```

### Menu Config

Defaults follow the **IBM Carbon** design system.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `anchor` | string | `"sidebar"` | `sidebar` or `free` (see above) |
| `title` | string | *null* | Menu title (displayed at top) |
| `titleIcon` | string | *null* | MDI icon next to title |
| `bgColor` | string | `"#161616"` | Menu background color (Carbon gray-100) |
| `textColor` | string | `"#F4F4F4"` | Item text color (Carbon gray-10) |
| `accentColor` | string | `"#0F62FE"` | Focus accent color (Carbon blue-60) |
| `fontSize` | integer | `16` | Font size (sp) |
| `cornerRadius` | integer | `0` | Corner radius (dp) — applies in `free` mode |
| `showBorder` | boolean | `true` | Show border |
| `borderColor` | string | `"#393939"` | Border color (Carbon gray-80) |
| `borderWidth` | integer | `1` | Border width (dp) |
| `showShadow` | boolean | `false` | Show drop shadow |
| `shadowElevation` | integer | `0` | Shadow elevation (dp) |
| `sidebarWidthDp` | integer | `0` | Force the sidebar width (dp), from 220 to 360; `0` = auto (see [Menu Sizing](#menu-sizing)) |
| `items` | array | `[]` | Array of menu items |

### Menu Item Types

| Type | Focusable | Description |
|------|-----------|-------------|
| `action` | Yes | Triggers a callback action on press |
| `submenu` | Yes | Opens a nested menu (children array) |
| `toggle` | Yes | HA entity toggle with live ON/OFF state (`…` while it is unknown). Pressing it switches the entity, or sends its `action` if it has one |
| `service` | Yes | Calls an HA service directly: `POST /api/services/<domain>/<service>` |
| `text` | No | Informational text (not interactive) |
| `close` | Yes | Closes the menu or returns to parent |

**Item structure:**

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | One of the types above |
| `label` | string | Display text |
| `icon` | string | MDI icon (e.g. `mdi:lightbulb`) |
| `action` | string | Callback action string (for `action`; optional for `toggle`) |
| `entity_id` | string | HA entity ID (for `toggle` and `service`) |
| `service` | string | HA service in `domain.service` form (for `service`, e.g. `scene.turn_on`) |
| `service_data` | object | Optional extra data for the `service` call |
| `children` | array | Nested menu items (for `submenu` only) |

**Full example:**

```json
{
  "title": "Home Control",
  "titleIcon": "mdi:home",
  "bgColor": "#1E1E1E",
  "textColor": "#FFFFFF",
  "accentColor": "#00E676",
  "items": [
    { "type": "action", "label": "Play Music", "icon": "mdi:play", "action": "play_music" },
    { "type": "submenu", "label": "Lights", "icon": "mdi:lightbulb-group", "children": [
      { "type": "toggle", "label": "Living Room", "icon": "mdi:lightbulb", "action": "toggle_living", "entity_id": "light.living_room" },
      { "type": "toggle", "label": "Bedroom", "icon": "mdi:lightbulb", "action": "toggle_bedroom", "entity_id": "light.bedroom" },
      { "type": "close", "label": "Back", "icon": "mdi:arrow-left" }
    ]},
    { "type": "text", "label": "v2.0" },
    { "type": "close", "label": "Close", "icon": "mdi:close" }
  ]
}
```

### D-pad Navigation

| Key | Action |
|-----|--------|
| **Up** | Previous item |
| **Down** | Next item |
| **Right** / **Enter** | Open submenu or trigger action |
| **Left** / **Back** | Return to parent menu |
| **Back** (root level) | Close menu |

### Focus styling (Carbon)

A focused item shows a **4dp vertical accent bar** (blue-60) on its left plus a gray-80 background fill — no rounded corners. This matches the IBM Carbon list-item focus treatment.

### Menu Sizing

- **Sidebar mode:** anchored to the left edge, full screen height, with a 1dp Carbon gray-80 divider on the right. Its width fits the longest text of the menu and its submenus, from **220dp to 360dp**, or is forced via `sidebarWidthDp` (same bounds). On a screen narrower than 900dp, it stops at 40% of the screen. A longer label scrolls while its item is focused. App versions up to 1.1 draw every sidebar 220dp wide on a TV, whatever `sidebarWidthDp` says.
- **Free mode:** the box uses `style.left/top/width/height` (percent of screen) with `cornerRadius` rounded corners. Allow about 51dp per item, and 63dp for the title, at the default font size.
- Scrolls if the items exceed the available height.

### Toggle Polling

Toggle items poll the Home Assistant REST API every **5 seconds** to update their ON/OFF state display. The endpoint used is `GET /api/states/{entity_id}` on the HA server, authenticated with the Bearer token. The address and token come from the TV's [configuration](#home-assistant-token) when the payload gives none. The state shows `…` until Home Assistant answers, and for an entity it reports as `unavailable` or `unknown`. In app version 1.1, it always stays at `…`.

Pressing a toggle that has no `action` calls `homeassistant.toggle` on its `entity_id`, and its state is asked again as soon as Home Assistant has answered. App versions up to 1.1 do nothing: give the toggle an `action`, or use a `service` item, if your menu must work there too.

---

## 13. Configuration

### Clock Overlay

A persistent clock overlay displayed on top of all content.

**Get:**
```
GET /api/config/clock
```

**Set:**
```
POST /api/config/clock
```

```json
{
  "enabled": true,
  "format": "HH:mm",
  "left": 85,
  "top": 3,
  "color": "#FFFFFF",
  "size": 28,
  "opacity": 0.8,
  "bgColor": "#000000",
  "bgOpacity": 0.0
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | boolean | `false` | Show/hide clock |
| `format` | string | `"HH:mm"` | Java SimpleDateFormat pattern |
| `left` | float | `85` | Horizontal position (%) |
| `top` | float | `3` | Vertical position (%) |
| `color` | string | `"#FFFFFF"` | Text color |
| `size` | integer | `28` | Font size (sp) |
| `opacity` | float | `0.8` | Text opacity |
| `bgColor` | string | `"#000000"` | Background color |
| `bgOpacity` | float | `0.0` | Background opacity |

**Format examples:** `HH:mm` (24h), `HH:mm:ss` (24h + seconds), `hh:mm a` (12h AM/PM)

Changes are applied **immediately** — no restart needed.

### Screen Dimming

Adds a semi-transparent overlay on top of the entire screen. Notifications display above it.

**Get / Set:**
```
GET /api/config/dimming
POST /api/config/dimming
```

```json
{
  "enabled": true,
  "color": "#000000",
  "opacity": 0.5
}
```

Applied immediately.

### Do Not Disturb (DND)

A simple kill switch that blocks all incoming `DISPLAY` notifications without stopping the HTTP server.

When DND is on:
- `POST /api/notify` returns `200 OK` but with `delivered: false`, `reason: "dnd_active"` (see [Delivery Response](#delivery-response))
- The overlay is never shown, no sound, no TTS
- `CLOSE` actions and all other endpoints keep working

**Get:**
```
GET /api/config/dnd
```
```json
{ "enabled": false }
```

**Set:**
```
POST /api/config/dnd
```
```json
{ "enabled": true }
```

Applied immediately, broadcast to the service via `PEEKIT_CONFIG_CHANGED`.

### Admin Mode

Unlocks the ability to create, modify, rename, and delete **official** templates.

**Get / Set:**
```
GET /api/config/admin
POST /api/config/admin
```

```json
{ "enabled": true }
```

### Start Menu Override

Configure which template is displayed when the user long-presses the Back button on the TV remote.

**Get / Set:**
```
GET /api/config/startmenu
POST /api/config/startmenu
```

```json
{
  "template_id": "uuid-of-menu-template",
  "template_name": "My Start Menu"
}
```

Set `template_id` to `""` to restore the default built-in start menu.

### Language

**Get:**
```
GET /api/config/language
```

```json
{ "language": "en" }
```

**Set:**
```
POST /api/config/language
```

```json
{ "language": "fr" }
```

Supported: `en`, `fr`, `de`, `es`, `nl`, `pt`. Both endpoints are **public** (no auth required).

This is the language of the Designer: the one it takes in a browser where none was chosen yet. The TV writes it too when its own language is chosen on the TV (Settings › Preferences). Setting it here does not change the language of the TV.

### Home Assistant Token

**Get (masked):**
```
GET /api/config/token
```

```json
{ "token": "exists", "masked": "eyJ***7890" }
```

**Set:**
```
POST /api/config/token
```

```json
{ "token": "eyJ0eXAiOiJKV1QiLCJhbGci..." }
```

The token is stored encrypted (`PeekSecure`).

### Home Assistant IP

The address of your HA server, used by every HA-backed feature (entity widgets, charts, camera snapshots, Assist). Stored encrypted, but returned **in the clear** by GET (it isn't a secret) to pre-fill the edit field.

**Get:**
```
GET /api/config/ha-ip
```

```json
{ "ip": "192.168.1.10:8123" }
```

**Set:**
```
POST /api/config/ha-ip
```

```json
{ "ip": "192.168.1.10" }
```

Accepts `host` or `host:port` (default port **8123** when omitted). An empty string clears it. Anything that isn't a valid `host[:port]` → `400`.

---

## 14. Service Status

```
GET /api/status
```

**Response:**

```json
{
  "status": "online",
  "version": "v10.9",
  "features": ["template_write", "bambu_lan", "bambu_cloud", "update_in_place", "reolink", "render", "ai_card", "mcp"],
  "device_name": "SHIELD Android TV",
  "api_key_required": true,
  "api_key_valid": true,
  "screen": {
    "width": 1920,
    "height": 1080,
    "density": 2.0
  },
  "permissions": {
    "overlay": true,
    "accessibility": false,
    "microphone": true,
    "keepalive": false
  }
}
```

This endpoint is **public** — no auth required. This is intentional: it allows companion apps (like peek-it Send) to check connectivity and validate API keys.

- `version` is the **internal API version** string (here `v10.9`) — independent of the app's user-facing `versionName`.
- `api_key_valid` reflects whether the `X-API-Key` you sent (if any) matches the configured key.
- `permissions` reports the runtime grants peek-it currently holds (overlay / accessibility / microphone / keepalive).

### Anti-kill protection (`permissions.keepalive`)

Some Android TV OEM memory managers (e.g. TCL's TGuard) can kill the peek-it foreground service under memory pressure, leaving the device unreachable until the internal watchdog fires (up to 15 min). peek-it ships an **opt-in keep-alive anchor**: an intentionally empty `NotificationListenerService`. Once the user grants **notification access** (TV: Settings > peek-it > Permissions, or the Designer's Settings > Permissions section), `system_server` keeps a permanent binding to the peek-it process and **re-binds it about 1 second after a kill**, which restarts the overlay service immediately. Notification content is never read — the callbacks are no-ops.

`permissions.keepalive` is `true` when notification access is granted. Integrations that see repeated connectivity drops can surface this flag to suggest enabling the protection. If the TV exposes no settings page for notification access, it can be granted via ADB:

```bash
adb shell cmd notification allow_listener net.jolabs40.peekit/net.jolabs40.peekit.NotificationKeepAliveService
```
- **`features`** is a feature-detection array — test for a capability by membership rather than by version number. Current flags:

  | Flag | Meaning |
  |------|---------|
  | `template_write` | HA-driven custom-template writing is available: [`POST /api/templates`](#write-a-custom-template), [`GET`/`DELETE /api/templates/{id}`](#write-a-custom-template), and [`save_as`](#save-as-template) on `/api/notify`. |
  | `bambu_lan` | [Bambu Lab print tracking](#20-bambu-lab-integration-lan-or-cloud) over the printer's local MQTT broker. |
  | `bambu_cloud` | [Bambu Cloud mode](#cloud-mode-bambu-account): account sign-in + tracking via Bambu's cloud MQTT broker (no Developer Mode required). |
  | `update_in_place` | `/api/notify` accepts [`update_in_place`](#live-updating-a-notification): refresh a visible notification without tearing its overlay down. |
  | `reolink` | [Reolink camera monitoring](#21-reolink-cameras-lan) over the cameras' local CGI API — detection alerts with no Home Assistant. |
  | `render` | [`POST /api/render`](#render-to-an-image): render a card to a PNG image without displaying it. Same version: lines take their color from `bgColor`, bar and gauge tracks default to `#393939`, an absent gauge `size` scales with the gauge, shadows follow the drawn pixels of elements without a background. |
  | `ai_card` | [Card assistant](#card-assistant): the user's own Claude designs and changes cards (`/api/ai/*`). Same version: `pictures` and `overflow` on [`/api/render`](#render-to-an-image). |
  | `mcp` | [MCP server](#mcp-server) on `POST /mcp`: design, show and save cards from Claude Desktop, Claude Code or any MCP client. |

---

## 15. Logs

```
GET /api/logs
```

Returns the service debug log file content, 2 MB at most: the oldest lines go first. Useful for troubleshooting notification delivery, HA connections, and sound playback issues.

---

## 16. Internationalization

The Designer web UI supports multiple languages. Locale files are served publicly:

```
GET /locales/en.json
GET /locales/fr.json
GET /locales/de.json
GET /locales/es.json
GET /locales/nl.json
GET /locales/pt.json
```

**Supported:** `en`, `fr`, `de`, `es`, `nl`, `pt`. The Android UI (strings.xml) ships the same six locales.

Each file holds the texts of the Designer interface, one key per text; the six files have the same keys.

The language preference is stored server-side and auto-detected in this order:
1. `localStorage` (browser)
2. `/api/config/language` (server setting)
3. `navigator.language` (browser locale)
4. Fallback: `en`

---

## 17. Overlay Behavior

### Notification Stack

peek-it supports up to **5 stacked notifications**. When a new notification arrives while one is already displayed:

- The current notification is **paused** (timer stops)
- The new one displays on top
- When the top one closes, the one underneath **resumes**

Sending `{"action": "CLOSE"}` always closes the **topmost** notification.

### Anti Burn-in

For persistent notifications (`duration: 0`), peek-it applies a subtle **pixel shift** to prevent OLED burn-in:

- Shifts by 2 pixels in a 4-step cycle
- Pattern: (0,0) → (2,0) → (2,2) → (0,2)
- Interval: every 2 minutes

The same protection applies to the clock overlay.

### WebView Synchronization

When a notification contains multiple WebView widgets:

1. All WebViews load in parallel
2. Each can signal readiness via `PeekBridge.notifyReady()`
3. The entry animation waits until **all** WebViews are ready (or 2s timeout)
4. This ensures everything appears at once, no janky half-loaded states

---

## 18. Limits & Constraints

| Resource | Limit |
|----------|-------|
| Notification stack depth | 5 |
| Custom sound file size | 2 MB |
| Sound formats | `.mp3`, `.ogg`, `.wav` |
| Screen position values | 0-100 (%) |
| TTS speed range | 0.5 - 2.0 |
| TTS pitch range | 0.5 - 2.0 |
| Custom templates without Premium | 3 (drafts are unlimited) |
| Sidebar menu width | 220dp to 360dp, 40% of the screen at most |
| Toggle polling interval | 5 seconds |
| Entry animation duration | 400ms |
| Exit animation duration | 300ms |
| WebView ready timeout | 2 seconds (5s max) |
| Anti burn-in cycle | 2 minutes |
| Default port | 8081 (configurable) |
| `/api/notify` rate limit (burst) | 20 requests |
| `/api/notify` rate limit (sustained) | 10 req/s |
| `/api/notify` payload size | 1 MiB |
| `/api/render` payload size | 1 MiB |
| `/api/render` concurrency | 1 render at a time (`429 busy` after 10 s) |
| `/api/ai/card` request length | 4,000 characters |
| `/api/ai/card` concurrency | 1 card at a time (`409 busy`) |
| Assist pipelines fetch timeout | 15 seconds |

### Security

- **Path traversal protection** on all file operations (templates, sounds, SVGs)
- **WebView permissions denied** (camera, mic, location)
- **CORS:** Reflected origin (not wildcard)
- **API key** required for everything but the [public endpoints](#authentication), one key per client

---

## 19. Error Responses

| HTTP Code | Meaning |
|-----------|---------|
| `200` | Success |
| `400` | Bad request (missing fields, invalid JSON, camera sent without its address or user) |
| `401` | Unauthorized (missing or invalid API key) |
| `403` | Forbidden (no device paired yet, path traversal attempt, admin mode required, [free version limit](#write-a-custom-template) reached) |
| `404` | Not found (template, sound, or SVG doesn't exist) |
| `409` | A template already has this name (`exists`) or was rewritten since you read it ([`changed`](#template-versions)); `/api/ai/card` is already working on a card (`busy`) |
| `413` | Payload too large (`/api/notify` over 1 MiB) |
| `429` | Rate limit exceeded (`/api/notify` token bucket empty), or another `/api/render` in progress |
| `500` | Internal server error |
| `503` | `/api/render` could not finish (timeout, renderer unavailable) |

Error response body:

```json
{ "error": "Description of what went wrong" }
```

---

## 20. Bambu Lab Integration (LAN or Cloud)

Track a **Bambu Lab 3D printer** live, overlaid on top of any app — **without Home Assistant**. peek-it subscribes to the printer's status feed (read-only MQTT) and renders a live progress card (gauge, layer, ETA, temperatures…). Two connection modes are available (`mode` in the config):

| | `lan` (default) | `cloud` |
|---|---|---|
| Broker | printer's local MQTT (`ssl://<printer-ip>:8883`, user `bblp`, password = Access Code) | Bambu's cloud broker (`us.mqtt.bambulab.com:8883`, authenticated with your Bambu account token) |
| Printer requirements | **LAN Mode + Developer Mode** | printer **bound to your Bambu account** (cloud-connected; no Developer Mode needed) |
| Camera tile | ✅ (X1/H2D/X2D) | ❌ (the RTSPS stream is LAN-only) |
| Works without Internet | ✅ | ❌ |
| Caveats | — | unofficial API (may break), token expires after ~3 months |

Both modes subscribe to the same `device/<serial>/report` topic with the same payload format, send a `pushall` request and merge the status deltas. peek-it only **reads** status — no print/control commands are ever sent (status pushes are not affected by Bambu's authorization control).

**LAN printer setup:** on the printer, enable **LAN Mode** *and* **Developer Mode** (Settings → LAN Mode on touchscreen models, or Settings → Network on P1/A1). Developer Mode is **mandatory on the H2D/X2D** — without it the printer accepts the connection but sends no data (`/api/bambu/test` returns `no_data`). Developer Mode keeps the printer LAN-only (no Bambu Cloud); local printing from Bambu Studio still works.

**Cloud printer setup:** the printer must be signed in to your Bambu account (LAN-only Mode disabled). Sign in to the account from peek-it — see [Cloud Mode](#cloud-mode-bambu-account).

### Get Config

```bash
curl http://<peek-it-ip>:8081/api/bambu/config -H "X-API-Key: KEY"
```

```json
{
  "enabled": true,
  "mode": "lan",
  "ip": "192.168.1.50",
  "serial": "01P00A000000000",
  "has_access_code": true,
  "access_code_masked": "1***9",
  "cloud_email": "",
  "has_cloud_token": false,
  "template_id": "",
  "camera_template_id": "",
  "camera": false,
  "dual_nozzle": true
}
```

The access code and the cloud token are secrets (stored encrypted) and are **never** returned in clear — only a masked form / boolean presence flags. `dual_nozzle` is only present once explicitly set.

### Set Config

```bash
curl -X POST http://<peek-it-ip>:8081/api/bambu/config \
  -H "Content-Type: application/json" -H "X-API-Key: KEY" \
  -d '{"enabled": true, "ip": "192.168.1.50", "serial": "01P00A000000000", "access_code": "12345678"}'
```

| Field | Type | Notes |
|---|---|---|
| `enabled` | bool | Start/stop the live tracking |
| `mode` | string | `"lan"` (default) or `"cloud"` — which broker to use |
| `ip` | string | Printer IP (optional `:port`, default `8883`) — LAN mode only |
| `serial` | string | Printer serial number (used in the MQTT topic) |
| `access_code` | string | LAN access code — **written only if non-empty** (an empty field never wipes the saved code) |
| `template_id` | string | *(optional)* id of the template used for the live card — see below |
| `camera` | bool | *(optional, Premium)* show the live camera video tile — see [Camera](#camera) |
| `camera_template_id` | string | *(optional)* custom template for the camera tile (use the `{{camera}}` placeholder) — empty = default tile |
| `dual_nozzle` | bool | *(optional)* display 1 or 2 nozzles (user choice; default = auto-detected from the report) |

The POST is a **partial update**: only the fields present in the body are written (e.g. `{"enabled": false}` alone toggles the tracking without touching anything else). Saving reconnects (or disconnects) the MQTT client automatically. Response: `{"status": "ok"}`.

### Get State

```bash
curl http://<peek-it-ip>:8081/api/bambu/state -H "X-API-Key: KEY"
```

```json
{
  "progress": 64, "remaining_min": 95, "layer": 50, "total_layer": 200,
  "stage_id": 0, "stage": "Printing", "gcode_state": "RUNNING", "file": "benchy",
  "nozzle": 220, "nozzle_target": 220, "nozzle2": 0, "nozzle2_target": 0,
  "bed": 60, "bed_target": 60, "chamber": 28,
  "dual_nozzle": false, "ever_received": true, "connected": true
}
```

`connected` = MQTT link up. `ever_received` = at least one status report received (if `connected` is true but `ever_received` is false → **Developer Mode is off** on the printer). `dual_nozzle` is true on H2D/X2D (two extruders).

### Test Connection

```bash
curl -X POST http://<peek-it-ip>:8081/api/bambu/test \
  -H "Content-Type: application/json" -H "X-API-Key: KEY" -d '{}'
```

Uses the saved config (or override with `ip`/`serial`/`access_code`/`mode` in the body). Connects to the broker selected by the mode, subscribes, waits for a first report, disconnects.

```json
{ "ok": true }
```

On failure: `{"ok": false, "reason": "<reason>"}` where `reason` is:

| reason | Meaning |
|---|---|
| `no_data` | Connected (TLS + auth OK) but no status report → LAN: **enable Developer Mode** (typical on H2D/X2D) ; cloud: printer offline or wrong serial |
| `unauthorized` | LAN: access code refused — cloud: **account token expired/revoked** → sign in again |
| `not_bound` | Cloud only: broker auth OK but the subscription was denied → the printer is **not bound to this Bambu account** (LAN-only Mode active on the printer) or the serial is wrong |
| `unreachable` | Broker unreachable / timeout |
| `not_configured` | Missing fields (LAN: IP/serial/access code — cloud: not signed in or serial missing) |

### Cloud Mode (Bambu account)

Cloud mode signs in to your **Bambu account** and tracks the printer through Bambu's cloud MQTT broker. No Developer Mode required — the printer just needs to be cloud-connected (bound to the account). Feature-detect with `"bambu_cloud"` in [`GET /api/status`](#14-service-status) `features`.

**Sign-in flow** (Bambu enforces email 2FA for everyone):

```bash
# 1. Login with the account password → Bambu emails a 6-digit code
curl -X POST http://<peek-it-ip>:8081/api/bambu/cloud-login \
  -H "Content-Type: application/json" -H "X-API-Key: KEY" \
  -d '{"email": "you@example.com", "password": "..."}'
# → {"status": "verify_code_sent"}

# 2. Exchange the emailed code for an access token (stored encrypted, ~3 months)
curl -X POST http://<peek-it-ip>:8081/api/bambu/cloud-verify \
  -H "Content-Type: application/json" -H "X-API-Key: KEY" \
  -d '{"email": "you@example.com", "code": "123456"}'
# → {"status": "ok", "serial": "01P00A000000000", "devices": [{"serial": "...", "name": "X1C"}]}
```

On success the mode switches to `cloud`, the token is stored encrypted, and the serial is auto-filled from the account's printer list (if it was empty). The password is **never stored** — it only transits to Bambu's API. Sign out with:

```bash
curl -X POST http://<peek-it-ip>:8081/api/bambu/cloud-logout -H "X-API-Key: KEY"
```

`cloud-login` / `cloud-verify` statuses:

| status | Meaning |
|---|---|
| `verify_code_sent` | Nominal: Bambu emailed a verification code → call `cloud-verify` |
| `ok` | Signed in (token issued) — includes `serial` + `devices[]` |
| `bad_credentials` | Email or password refused |
| `invalid_code` | Wrong or expired verification code (codes last 5 minutes) |
| `mfa_unsupported` | The account uses app-based 2FA (TOTP) — not supported, use email verification |
| `unreachable` / `error` | Bambu Cloud unreachable / unexpected response |

**Good to know:**
- Accounts created with **Google/social sign-in have no password** — set one via Bambu's "Forgot password?" flow first (social login keeps working alongside).
- The token lasts **~3 months**; when it expires, `/api/bambu/test` returns `unauthorized` → sign in again.
- The **camera tile is unavailable** in cloud mode (the RTSPS stream only exists on the LAN).
- This relies on Bambu's **unofficial** cloud API — it may change or break without notice.

### Live Card & Placeholders

The live card is rendered from an official template **`BambuPrint.json`** using native FREE widgets (`gauge`, `bar`, `text`). It updates in place as the print progresses (throttled), shows a "finished" card at the end, and an urgent card on failure (overrides DND).

Available **placeholders** (filled live by the tracker, not by `params`): `{{progress}}`, `{{stage}}`, `{{layer}}`, `{{total}}`, `{{eta}}`, `{{file}}`, `{{nozzle}}`, `{{bed}}`, `{{chamber}}`, plus `{{nozzle_target}}` / `{{bed_target}}`. For dual-nozzle printers (H2D/X2D): `{{nozzleL}}` (left) / `{{nozzleR}}` (right) and `{{nozzles}}` — a ready-made line formatted by the **`dual_nozzle`** toggle (`Nozzle NN°C` for 1, `L NN°C / R NN°C` for 2). `{{bed_label}}` and `{{chamber_label}}` hold the words “Bed” and “Chamber”. Like the word in `{{nozzles}}` and `{{stage}}`, they are **localized** to the app language (6 languages; rare calibration phases fall back to a humanized label).

**Custom card:** create your own template (`POST /api/templates`) using these placeholders, then point the tracker at it with `template_id` in `/api/bambu/config`. Resolution order: configured `template_id` → a template with id `bambu_print` → official `BambuPrint.json`.

**Show on demand from a menu:** add a menu item with `"action": "sys:bambu"` to display the card with the **current values**. (Using `nav:replace:<id>` would show the raw `{{placeholders}}`, because only the Bambu tracker fills them.)

### Camera

A **live camera video tile** can be shown next to the print card — **fully in-app, no go2rtc**. Enable it with `camera: true` in `/api/bambu/config` (Premium feature, **LAN mode only** — the camera stream is not reachable through the cloud).

The X1 / H2D / X2D camera is an **RTSPS** stream (`rtsps://<ip>:322/streaming/live/1`, LIVE555, Digest auth) that Media3 cannot play directly (no RTSP-over-TLS). peek-it runs an internal RTSP proxy that terminates TLS, handles the Digest auth, rewrites the canonical URI, sanitizes the SDP and relays the interleaved RTP — so the built-in `video` widget plays it. Requires **LAN-only Liveview** enabled on the printer, and only **one camera connection** is allowed at a time (peek-it *or* Bambu Studio).

> P1 / A1 / A1 mini use a different proprietary "chamber image" protocol (TCP 6000) and are **not** supported by the camera tile.

**Custom camera tile:** by default the tile is a simple video widget below the print card. To design your own (framing, label, print info…), create a template (`POST /api/templates`) containing a `video` widget whose content is the **`{{camera}}`** placeholder, then set `camera_template_id` in `/api/bambu/config`. The tracker substitutes `{{camera}}` with the live stream URL plus all the tracking placeholders (`{{progress}}`, `{{file}}`…). It's a separate overlay shown once (so the video stays stable while the print card refreshes).

**Diagnostic:**

```bash
curl http://<peek-it-ip>:8081/api/bambu/camera-test -H "X-API-Key: KEY"
```

Starts the proxy and probes the stream via Media3. Response `{"ok": true, "width": 1920, "height": 1080}` or `{"ok": false, "reason": "<reason>"}` (`timeout` | `no_video` | `unreachable` | `not_configured` | `cloud_mode` — switch to LAN mode for the camera).

---

## 21. Reolink Cameras (LAN)

Show a **camera alert on your TV the moment someone walks in front of it** — **without Home Assistant**. peek-it polls your Reolink cameras' local CGI API, and when a detection *appears*, it renders a card with a fresh snapshot, the event type and a "Live view" button. Feature-detect with `"reolink"` in [`GET /api/status`](#14-service-status) `features`.

Read-only: peek-it never sends a control command (no PTZ, no settings write). Everything stays on the LAN — no cloud, no Reolink account.

### How detection works

The AI runs **inside the camera**, not on the TV. peek-it asks it what it currently sees:

| | |
|---|---|
| Source | `GetEvents` (one call: AI + motion + **visitor**), falling back to `GetAiState` + `GetMdState` |
| Events | person · vehicle · animal · motion · **visitor** (video doorbell button) |
| Trigger | **Rising edge only** — a detection that *appears* fires a card; one that persists does not re-fire |
| Latency | ≈ the poll interval (default **2 s**, configurable 1–30 s) |
| Anti-spam | Per-camera hold-off (default **60 s**) |
| Auth | `Login` → token (1 h lease), cached and renewed automatically |

**Two protocols, picked automatically.** Recent firmwares answer `GetEvents`, which returns everything in one request — and is the **only** source of the `visitor` flag, i.e. someone pressing a video doorbell. Older ones refuse it (`rspCode: -9`); peek-it then remembers the refusal and falls back to `GetAiState` + `GetMdState` for that camera. *Verified: a Reolink Video Doorbell PoE supports `GetEvents`; an RLC-410-5MP does not.*

Watch out for one asymmetry: under `GetEvents`, motion is reported as `md.alarm_state`, whereas standalone `GetMdState` uses `state`. Detection types the integration doesn't watch (`face`, `package`) are ignored silently.

> **Why polling and not ONVIF push?** Push would cut latency to ~1 s, but requires an ONVIF event subscription the camera may not expose. Polling the CGI API works on every Reolink that has the local API enabled. The trade-off is a request every couple of seconds per camera — negligible on a LAN.

**Cameras without AI still work.** Older models answer `GetAiState` with `"not support"` (`rspCode: -9`). `POST /api/reolink/probe` detects this and hands back the camera with `person:false, motion:true`, so it monitors plain motion instead — a camera is never saved watching an event type it cannot report. peek-it also remembers the refusal and stops asking for AI state on that camera, saving one request per poll. *Verified on an RLC-410-5MP (firmware v3.0.0.116).*

### Reolink Config

```bash
curl http://<peek-it-ip>:8081/api/reolink/config -H "X-API-Key: KEY"
```

```json
{
  "enabled": true,
  "poll_ms": 2000,
  "cooldown_s": 60,
  "alert_ms": 15000,
  "urgent": true,
  "sound": "",
  "cameras": [
    { "id": "95270005ABCDEF01", "uid": "95270005ABCDEF01", "ip": "192.168.1.50", "name": "Portail",
      "model": "RLC-810A", "channel": 0, "username": "admin",
      "has_password": true, "password_masked": "s***t",
      "person": true, "vehicle": false, "pet": false, "motion": false,
      "sub_stream": true, "template_id": "" }
  ]
}
```

```
POST /api/reolink/config
```

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `false` | Start/stop monitoring |
| `poll_ms` | int | `2000` | Poll interval, clamped to 1000–30000 |
| `cooldown_s` | int | `60` | Per-camera hold-off after an alert (0–3600) |
| `alert_ms` | int | `15000` | Alert card display time (3000–120000) |
| `urgent` | bool | `true` | Send the card with `priority:"urgent"` → **bypasses DND** |
| `sound` | string | `""` | Alert sound; `""` = TV default, `"none"` = silent |
| `delete` | string | — | Remove a camera by `id` (also wipes its stored password) |
| `camera` | object | — | Add/update a camera (see below) |
| `password` | string | — | Stored encrypted (`SecurePrefs`); **written only if non-empty** — omitting it never wipes the saved one |

The POST is a **partial update**: only the fields present in the body are written. Saving reloads the monitoring loop. Response: `{"status":"ok"}`. A `camera` without an `ip`, or with an empty `username` (left out, it is `admin`), is refused with `400 {"error":"incomplete"}`, and nothing of the request is saved; app versions up to 1.1 answer `ok` without saving it.

### Cameras

A `camera` object carries `ip`, `username`, `channel`, the watched event types, and the stream preference:

```json
{ "camera": { "uid": "95270005ABCDEF01", "ip": "192.168.1.50", "name": "Portail",
              "channel": 0, "username": "admin",
              "person": true, "vehicle": true, "pet": false, "motion": false,
              "sub_stream": true, "template_id": "" },
  "password": "…" }
```

- **`id` is derived**, not supplied: the camera's Reolink **UID** when the firmware exposes one, else its **serial**, else `ip#channel`. Older firmwares report no `uid` at all (an RLC-410-5MP on v3.0.0.116 exposes `serial` only) — without the serial fallback those cameras would be keyed by IP address and lose their identity on the next DHCP lease. Responses carry both the derived `id` **and** the raw `uid`, so a client that reads a camera and posts it back (e.g. toggling a watched event type) can return `uid` unchanged and keep the same identity.
- **`channel`** is `0` for a standalone camera, `0..N` for a channel behind an NVR — **one config entry per channel** you want to watch.
- **`sub_stream`** picks the RTSP sub-stream (lighter, faster to negotiate) over the main one for the live tile.
- `person`/`vehicle`/`pet` only fire on models whose AI supports them; `motion` fires on anything that moves (foliage, rain, headlights) — it's the fallback for non-AI models.
- **`visitor`** is the doorbell button. `probe` turns it on automatically when the model reports it (`supports_visitor`), because on a TV that is the signal you actually want. It also outranks every other event: if someone rings while standing in front of the lens, the card says *someone rang*, not *person detected*.

**Per-camera alert overrides.** An exposed gate camera and a critical entrance camera don't deserve the same behaviour, so four settings can be overridden per camera. The sentinel value means *inherit*, and it is the default — an existing config keeps behaving exactly as before.

| Field | Sentinel (inherit) | Overrides |
|---|---|---|
| `cooldownS` / `cooldown_s` | `-1` | the global hold-off |
| `alertMs` / `alert_ms` | `-1` | the global alert duration |
| `urgentMode` / `urgent_mode` | `-1` | the global urgent flag — `0` forces normal, `1` forces urgent |
| `sound` | `""` | the global sound |
| `templateId` / `template_id` | `""` | the alert card template |

Note `0` is a real value for `cooldownS` (alert on every rising edge), not an inheritance marker — that's why the sentinel is `-1`. The camera object accepts **both** the Java field names and the snake_case names the API returns, so a client can read a camera and post it straight back without renaming anything.

### Discovery & Identification

```
GET /api/reolink/discover
```

Runs an **ONVIF WS-Discovery probe** plus a `/24` sweep, and returns candidate addresses:

```json
{ "addresses": [ { "ip": "192.168.1.50", "already": true }, { "ip": "192.168.1.51", "already": false } ] }
```

The sweep sends an *unauthenticated* request and recognises Reolink by its error reply — **no credentials ever go out during discovery**. Results are cached 30 s and single-flighted (a `/24` sweep is ~254 connections).

Discovery only yields addresses. Name, model, UID and AI capabilities need authentication:

```
POST /api/reolink/probe
```

```json
{ "ip": "192.168.1.50", "username": "admin", "password": "…", "channel": 0 }
```

```json
{ "ok": true, "id": "95270005ABCDEF01", "uid": "95270005ABCDEF01", "ip": "192.168.1.50",
  "name": "Portail", "model": "RLC-810A", "channel": 0, "person": true, "motion": false }
```

`person` comes back `true` only if the model's AI supports person detection; otherwise `motion` is set instead, so the returned object can be posted to `/api/reolink/config` as-is.

On failure: `{"ok":false,"reason":"unauthorized|unreachable|not_configured"}`. Nothing is saved — feed the result into `POST /api/reolink/config` to persist it.

> Credentials are accepted **in the POST body only**, never as query parameters (which would land in logs), and are never returned — only a masked form.

### State, Snapshot & Preview

```
GET /api/reolink/list                 # cameras + current detection state
GET /api/reolink/state?id=<id>        # one camera's detection state
POST /api/reolink/test  {"id":"…"}    # {ok} or {ok:false, reason}
POST /api/reolink/show  {"id":"…"}    # render the card on the TV now
```

```json
{ "online": true, "visitor": false, "person": true, "vehicle": false, "pet": false, "motion": false,
  "supports_visitor": true, "supports_person": true, "supports_vehicle": true, "supports_pet": true }
```

```
GET /api/reolink/snapshot?id=<id>&t=<stamp>
```

Returns a **JPEG**. On an alert, the image captured at the moment of detection is served; otherwise a fresh capture is taken. The `t` parameter is the alert timestamp — it keeps the URL **stable while a card is on screen** (Glide caches by URL, so the image doesn't flicker) and **different on the next alert** (so the image is fresh).

### Alert Card & Placeholders

The card is rendered from the official template **`ReolinkAlert.json`** using FREE widgets (`box`, `text`, `image`, `button`). Resolution order: the camera's `template_id` → a template with id `reolink_alert` → the official file.

Available **placeholders**: `{{name}}`, `{{id}}`, `{{model}}`, `{{event}}` (localized in 6 languages), `{{icon}}` (MDI icon matching the event), `{{event_color}}`, `{{time}}`, `{{snapshot}}` (local snapshot URL), plus the raw state flags `{{person}}`, `{{vehicle}}`, `{{pet}}`, `{{motion}}`, `{{online}}` and the button labels `{{live_label}}` / `{{close_label}}`.

Placeholders are substituted in each element's `content`, `action`, `icon` **and colors** (`style.color`, `style.bgColor`, `style.borderColor`). That last one is what makes `{{event_color}}` work: it resolves to Carbon red on a real detection and to neutral grey when the card is opened on demand with nothing to report — otherwise a card summoned from a menu announces "no detection" in alarm red.

**Card actions** — usable from a menu item or a custom template:

| Action | Effect |
|---|---|
| `reolink:<id>` | Show the camera's card with current values |
| `reolink:<id>:live` | Open the live RTSP video tile (⭐ **Premium** — uses the [`video`](#video) widget) |
| `reolink:<id>:close` | Close both the card and the live tile |

The **live tile** is a separate overlay carrying the RTSP stream. It auto-closes after 60 s. Its own template can be supplied under the id `reolink_live` using the `{{stream}}` placeholder; otherwise a default tile is built. RTSP transport is forced to TCP, which is what makes auth-protected Reolink streams negotiate correctly.

> **Snapshot first, live on demand.** The alert card shows a still image because it appears instantly; an RTSP stream takes 3–4 s to negotiate. That is why the live view sits behind a button rather than firing automatically.

---

## 22. Claude: Card Assistant and MCP Server

Describe a card in everyday words and let **your own Claude** design it. Claude writes the card, the TV draws it with its real engine, Claude looks at the picture and fixes what is wrong. Nothing shows in the living room and nothing is saved until you accept the result.

Feature-detect with `"ai_card"` (the assistant, `/api/ai/*`) and `"mcp"` (the MCP server, `/mcp`) in [`GET /api/status`](#14-service-status) `features`.

> Claude is a service by Anthropic. peek-it is not affiliated with Anthropic: every request runs on your own Claude account.

### Connect your Claude

In the Designer, open **Settings > Claude** and pick the way that fits your account. The steps are written there, with the links and the buttons.

| Way | Account needed | How it works |
|-----|----------------|--------------|
| **API key** | [Claude Console](https://platform.claude.com/), separate from claude.ai, pay as you go | Everything happens in the Designer, from the request field under the screen. The TV calls the Claude API itself. |
| **Claude Desktop** | Any Claude plan, Free included (Windows, macOS) | Download the extension your TV prepares, open it, then give Claude the 6-digit [pairing code](#pairing). Claude designs, shows and saves cards from a normal conversation. |
| **Claude Code** | Paid plan or Console account | Type the pairing code in the Designer: it answers with the command to run once. |
| **Copy and paste** | Any Claude plan | Copy the request the TV prepares, paste it into Claude, paste the answer back. Nothing to install. |

**Sent to Claude:** your request and, when you change a card, its texts, colors, layout and picture. Also the **Home Assistant values you ticked** (Settings > Claude > Home Assistant values): their id, name and present state. When Claude shows one as a chart, its **history** is drawn in the picture of the card Claude looks at (not with copy and paste, which sends no picture).
**Never sent:** addresses (cameras, pictures, web pages, devices), what your buttons and menus send to your home (the code of a lock), the passwords saved on the TV, the Home Assistant token, the entities you have not ticked, your photos, the pictures of your cameras. Claude sees "(hidden: …)" or a gray frame instead, and the TV puts the real value back.

### Card Assistant

All of these need `X-API-Key`. The API key of your Claude account is stored encrypted, accepted in a POST body only, and never returned.

| Endpoint | Body | Response |
|----------|------|----------|
| `GET /api/ai/config` | | `{provider, has_key, key_masked, model, model_name, default_model, models[], prices_as_of, tv_address}` |
| `POST /api/ai/config` | `{api_key?, model?}`; `"api_key": ""` forgets the key | Same as `GET` |
| `POST /api/ai/test` | `{api_key?}`, default: the saved one | `{ok: true, models[]}` or `{ok: false, reason}`. Free of charge; does not tell whether there is credit left |
| `POST /api/ai/card` | `{prompt, elements?, language?}` | The job, as below. `409 busy` while another one runs |
| `GET /api/ai/card` | | The current or last job, `{"state": "idle"}` if there is none |
| `POST /api/ai/card/cancel` | | The job |
| `POST /api/ai/request` | `{prompt, elements?, language?}` | `{text}`: the request to paste into Claude. No key needed |
| `POST /api/ai/answer` | `{answer, elements?}` | `{result, correction?}`: reads the answer pasted back. `correction` is a follow-up to paste in the same conversation when the TV measured a problem |
| `GET /api/ai/entities` | | `{ok, reason?, entities[], shared[], max}`: the [entities](#entity-list) of the home, and the ids Claude may use |
| `POST /api/ai/entities` | `{shared: ["sensor.pool"]}`, the whole list | `{shared}`. `400 invalid_entities` or `too_many_entities` |
| `GET /api/ai/extension?language=fr` | | The Claude Desktop extension (`.mcpb`), set to this TV's address |

- `prompt`: what the card should show, or what to change (4,000 characters at most).
- `elements`: the card to change, in the [widget format](#2-widget-types). Leave it out to create a card.
- `language`: `en`, `fr`, `de`, `es`, `nl` or `pt`, used when the request itself does not tell. Default: the app's.

```bash
curl -X POST http://TV_IP:8081/api/ai/card -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" -d '{"prompt": "The washing machine is done"}'

curl http://TV_IP:8081/api/ai/card -H "X-API-Key: YOUR_KEY"   # every second, until "done"
```

```json
{
  "id": "4f0c…", "state": "done", "elapsed_ms": 21400, "ago_ms": 300,
  "prompt": "The washing machine is done", "created": true,
  "result": {
    "summary": "A small card at the bottom right says the laundry is done.",
    "name": "Laundry done",
    "animationIn": "slide_left",
    "changed": true,
    "elements": [ { "type": "box", "style": { "…": 0 } } ],
    "warnings": [ { "index": 2, "code": "text_cut", "label": "Cotton 40 °C" } ],
    "image": "data:image/png;base64,…",
    "usage": { "model": "Claude Opus 5.5", "input_tokens": 9800, "output_tokens": 1900, "cost_usd": 0.0572 }
  }
}
```

- `state`: `running`, `done`, `failed` or `cancelled`. While running, `step` is `thinking`, `writing`, `drawing` (the TV draws the card) or `reviewing` (Claude looks at the picture), and `written` counts the characters received. `failed` comes with `reason` and `detail`.
- `result.elements` is a complete card: show it with [`/api/notify`](#display-a-notification) or keep it with [`POST /api/templates`](#write-a-custom-template).
- `usage` gives the tokens and an **estimated** cost, from the prices known to the app (`prices_as_of`); your Console account is the reference.
- `warnings` lists what is left to check (`index` = position in `elements`): `text_cut`, `word_split`, `text_too_small`, `off_screen`, `unknown_icon`, `bad_color`, `not_a_number`, `gauge_not_round`, `too_many`, `button_no_action`, `button_unreadable`, `needs_address`, `unknown_entity` (a live value without a ticked entity), `live_premium` (live values need Premium; `index` is -1), `chart_too_small`, `chart_no_data` (no number over the period).
- `reason`: `no_key`, `invalid_key_format`, `unauthorized`, `forbidden`, `workspace_required`, `no_credit`, `spend_limit`, `rate_limited`, `overloaded`, `model_unavailable`, `refused`, `truncated`, `timeout`, `unreachable`, `tls_error`, `server_error`, `bad_request`.

### MCP Server

```
POST /mcp
```

The TV is itself an [MCP](https://modelcontextprotocol.io) server (Streamable HTTP, stateless, plain JSON responses), usable by any MCP client **on the same network**. Protocol revisions: `2026-07-28`, and `2025-11-25`, `2025-06-18`, `2025-03-26` through `initialize`.

Authentication: a [device key](#pairing) in `X-API-Key`, or in `Authorization: Bearer` for clients that only know that one.

```bash
claude mcp add --transport http --scope user peek-it http://TV_IP:8081/mcp --header "X-API-Key: YOUR_KEY"
```

| Tool | What it does | On the TV |
|------|--------------|-----------|
| `tv_status` | Name, version, screen, features | nothing |
| `design_guide` | How to design a card for this screen | nothing |
| `list_entities` | The Home Assistant values the user ticked, to show live with `ha_entity`, or their history with `ha_chart` | nothing |
| `render_card` | Draws a card as a PNG and reports what does not fit | nothing |
| `show_card` | Shows a card on top of the programme | visible in the room |
| `close_card` | Removes it | |
| `list_templates`, `get_template` | The TV's templates | nothing |
| `save_template`, `delete_template` | Keeps or deletes a custom template. Replacing one keeps its duration, animations, sound and default values; one that was rewritten since it was read is refused | changes the templates |

`get_template` replaces what is private with a reference (`hidden:…`): addresses of cameras, pictures, web pages and devices, Home Assistant service calls and entities the user has not ticked, lines of a menu. Leave it as it is, in the same field: the TV puts the real value back when it draws, shows or saves the card. The order of the elements may change; a reference that leads nowhere is refused, and reading the template again gives a fresh one.

> **Custom connectors of claude.ai do not work here**: they are called from Anthropic's cloud, which cannot reach a TV on your home network. The Claude Desktop extension and Claude Code run on your computer, so they can.

---

## License

peek-it is proprietary software by [jolabs40](https://github.com/jolabs40).

This documentation describes the public HTTP API exposed by the peek-it TV Android application.

---

*Built with obsessive attention to JSON and an unreasonable love for TV overlays.*
