# Tunnel — Connect This Device to Your Aura Friday Account

**One approval. Zero passwords. All your devices on an encrypted mesh.**

[![License](https://img.shields.io/badge/license-Proprietary-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-lightgrey.svg)](https://github.com/AuraFriday/mcp-link-server)

---

## What This Means For You

### 1. One-QR Device Enrollment

No passwords. No SSH keys. No complex configuration. Run `connect`, scan the QR code (or open the link) on ANY device already signed into your Aura Friday account, tap "Admit to my Den" — and this machine is permanently enrolled. That single tap both authenticates the device AND connects it to your mesh. The old two-step OIDC device-code login is gone.

### 2. All Your Devices, One Encrypted Mesh

After enrollment, this machine can reach all your other Aura Friday devices — your phone, your other PCs, your TV, your Raspberry Pi — over an encrypted iroh QUIC mesh. Tools on one device become callable from any other through Den. The connection persists silently; no repeated logins.

### 3. Account-Based, Not Password-Based

Your identity comes from your existing social account (Google, Microsoft, LinkedIn, GitHub, or PayPal) via Keycloak. The browser login happens on the account portal (`auth.aurafriday.com`), so none of the provider's device-flow restrictions apply. After the ONE admission ceremony, the device reconnects silently with a durable sync token — no browser needed ever again.

---

## How Enrollment Works (One-QR Flow)

```
┌─────────────────────┐                  ┌──────────────────────────┐
│  This Device        │                  │  Any Device With Browser │
│  (being enrolled)   │                  │  (already signed in)     │
│                     │                  │                          │
│  1. tunnel connect  │                  │                          │
│     → files claim   │                  │                          │
│     → shows URL/QR ─┼──── open URL ───►│  3. See device identity  │
│                     │                  │     + connection location│
│  2. polls for       │                  │                          │
│     approval...     │                  │  4. Tap "Admit to my Den"│
│                     │◄─── approved ────┤     → device gets token  │
│  5. token received  │                  │                          │
│     → syncs         │                  │                          │
│     → mesh active   │                  │                          │
└─────────────────────┘                  └──────────────────────────┘
```

Key properties:
- A device can **never approve itself** — a separate human decision is required.
- A **removed device** cannot re-admit itself — it needs a fresh ceremony approval.
- The ceremony URL works on **any device/browser** signed into the target account.
- The sync token is **durable** — no refresh, no expiry (until revoked by the owner).

---

## Three States

| State | Meaning | How to Get There |
|-------|---------|-----------------|
| **CLAIMED** | This device holds a sync token (enrolled in an account) | `connect` (one-time ceremony) |
| **ENABLED** | The user wants this device on the mesh (settings flag) | `activate` or `connect` |
| **ACTIVE** | The iroh endpoint is bound and this device is syncing | `activate` (or auto-start on boot) |

---

## Operations

| Operation | Purpose |
|-----------|---------|
| `readme` | Documentation + unlock token |
| `connect` | One-QR enrollment: file admission claim, show ceremony URL, poll for owner's tap |
| `activate` | Go online with no browser (uses stored sync token) |
| `deactivate` | Go offline (stays enrolled; re-activate later with no browser) |
| `status` | Report CLAIMED/ENABLED/ACTIVE, EndpointId, connected peers |
| `logout` | Forget stored credential (next connect needs the ceremony again) |
| `sync` | One den sync round trip: push state, learn membership + roster + apply portal intents |
| `claim_status` | Poll a pending admission claim (from a prior timed-out connect) |
| `den_url` | The ONE canonical management URL for this device (for tray/CLI launchers) |

---

## Typical Usage

### First-Time Enrollment

```json
{"input": {"operation": "connect", "device_name": "Office PC", "tool_unlock_token": "..."}}
```

Returns a `ceremony_url`. Open it on any device signed into your account. Tap "Admit to my Den". Done.

### Subsequent Activations (No Browser)

```json
{"input": {"operation": "activate", "tool_unlock_token": "..."}}
```

Goes online silently using the stored token. This is also what happens automatically on boot when `auto_start` is enabled.

### Checking Status

```json
{"input": {"operation": "status", "tool_unlock_token": "..."}}
```

Returns: claimed (bool), enabled (bool), active (bool), endpoint_id, relay_ready, connected_peer_count.

---

## Portal Intents (Remote Device Management)

The portal (`account.aurafriday.com/den.html`) can queue **intents** for this device — commands like "pair with this other device", "change exposure", "kick a peer", or "set idle policy". On each sync cycle (every 60s, or immediately when the coordinator pushes), this device:

1. Pulls pending intents from the portal
2. Applies them locally through the `den` tool
3. Reports results back to the portal

This means you can manage device pairings from the web portal without touching the device itself.

---

## Coordinator Wake-Client

For near-instant intent delivery, this device maintains a held connection to a pinned coordinator (iroh QUIC, ALPN `af/den-coord/1`). When the portal wants this device to sync NOW (e.g., after you tap "Pair" on den.html), the coordinator sends a `checkin_now` frame and the sync fires within 1-2 seconds instead of waiting for the 60s poll.

The wake-client:
- Dials pinned coordinator identities (slots 1-3) with exponential backoff
- Verifies the handshaken remote id against the pinned stack (MITM-proof)
- Holds the connection open indefinitely (reconnects if dropped)
- Is purely an optimization — the 60s poll is the correctness backstop

---

## Security Properties

- **One-QR admission** means a compromised device can never silently re-admit itself after removal.
- **Durable sync token** (mode 0600 on disk) — not a rotated refresh token; revocation is instant and server-side.
- **Cooperative removal**: if the owner removes this device from the Den via the portal, the next sync disables the tunnel locally and the device loses relay access immediately.
- **Pinned coordinator identity**: the wake-client verifies the coordinator's cryptographic id before trusting its frames. A MITM cannot trigger arbitrary syncs.

---

## Auto-Start Behavior

When `enabled: true` and `auto_start: true` (set automatically on successful enrollment):
- The tunnel activates silently on server startup
- The periodic den sync thread starts (60s cycle)
- The coordinator wake-client thread starts
- All of this happens with no browser, no user interaction

---

## Management

After enrollment, manage this device at:
**https://account.aurafriday.com/den.html**

From there you can:
- See all your enrolled devices and their online status
- Pair/unpair devices with each other
- Change tool exposure between devices
- Remove a device from your Den (immediate, enforced server-side)
- Set readiness policies (idle-teardown stance)

---

## Requirements

- The `peer` tool + bundled `iroh` package (for the actual mesh endpoint)
- Network access to `account.aurafriday.com` (for sync) and the relays (for device-to-device)
- A browser on ANY device for the one-time admission ceremony (not necessarily this device)

---

> 🧠 **For AI agents:** Use `tunnel` when the user wants to link this machine to their Aura Friday account, or when you need to check if the device is enrolled and online. After enrollment, the `den` umbrella tools handle cross-device work automatically. Run `connect` for first-time setup, `activate` to go online, `status` to check the current state.
