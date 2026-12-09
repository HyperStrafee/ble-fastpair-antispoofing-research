# Bypassing Android's BLE Fast Pair Anti-Spoofing (Research Write-up)

**Author:** Sait Bayat
**Date:** December 2026
**Status:** Reported to Google VRP (Issue 595063905) — classified as *Infeasible* (availability/nuisance, below reward threshold). Published for defensive and educational purposes.

> ⚠️ **Responsible-use note.** This write-up explains *why* a defense is weak and *how to fix it*. It deliberately does not include a turnkey tool. The goal is to help platform and accessory vendors harden Fast Pair, not to enable notification spam/harassment. Only test against devices you own.

---

## TL;DR

Google Play Services (GMS) shows a "Fast Pair" pairing notification when it sees a nearby BLE accessory advertising a known model ID **and** exposing the expected GATT service. GMS defends against fake devices by (1) requiring the GATT service and (2) blocking repeating MAC addresses. Both layers can be defeated together: emulate the GATT service, then **rotate the BLE MAC address** each cycle. Because the anti-spoofing/blocking state is keyed on the MAC address, rotating it resets detection and allows sustained spoofed pairing notifications on Android 15/16.

**Important limitation:** this is a spoofing/nuisance issue. Tapping "Connect" fails the real Key-based Pairing handshake, so **no actual pairing, data access, or code execution occurs.** This is why Google triaged it as availability-only.

---

## Background: how Fast Pair triggers a notification

```
BLE Advertisement            GATT Connection             Notification
[ Service Data:      ]  -->  [ GATT Service 0xFE2C ] -->  "Pixel Buds
  UUID 0xFE2C                  4 characteristics            wants to connect"
  3-byte Model ID ]            (read/write/notify) ]
```

The Fast Pair GATT service (UUID `0xFE2C`) exposes four characteristics:

| Characteristic | Function | Properties |
|---|---|---|
| `fe2c1233` | Model ID | Read |
| `fe2c1234` | Key-based Pairing | Write, Notify |
| `fe2c1235` | Passkey | Write, Notify |
| `fe2c1236` | Account Key | Write |

When GMS receives a Fast Pair advertisement, it connects over GATT and checks for this service. **No service -> no notification.** This is why old-style raw BLE advertisement spam does not work on modern Android.

## The anti-spoofing layer

Exposing the service once is not enough. GMS applies a layered defense:

| Time | GMS behavior |
|---|---|
| 0-3 s | Receives advertisement, opens GATT connection |
| 3-5 s | Validates service, shows notification |
| ~10 s | Runs spoofing detection, persists state to disk |
| 10+ s | Same **MAC + model ID** is now blocked |

Two notable properties:

- The blocked state is **persisted to disk** and survives a reboot (cleared only via `pm clear com.google.android.gms`).
- Tapping **"Connect"** starts a real Key-based Pairing handshake; a spoofed server has no valid key, so it fails and the model ID is blocked immediately.

## The weakness: identity is tied to the MAC address

The core finding is simple: **GMS tracks device identity (and therefore the blocked state) primarily by BLE MAC address.** The BLE MAC is fully attacker-controlled and can be changed at will on a Linux BLE controller.

High-level cycle (conceptual, not a complete tool):

```
loop:
    set a new locally-administered BLE MAC   # e.g. via btmgmt public-addr
    advertise the Fast Pair service + a known model ID
    wait for the notification window (~10 s)
    tear down, brief cooldown
    repeat
```

Because each new MAC looks like a brand-new device, the previously-blocked state never matches, and GMS restarts validation from scratch. A secondary model-ID-based throttle exists but is weak: a short cooldown between cycles is enough to keep notifications flowing.

An additional observation: multiple near-simultaneous advertisements within a short window are not well deduplicated, which amplifies notification volume — further evidence that rate limiting is insufficient.

## What actually works (and what doesn't)

- Of 16 tested Fast Pair model IDs, only **Pixel Buds** IDs reliably triggered notifications in testing — suggesting validation differs by model ID (possibly looser criteria for Google's own products, or OEM-side filtering by Samsung/Honor).
- Tested on Samsung Galaxy S21 FE (Android 16) and Honor Pad X7 (Android 15), GMS `26.46.33`.
- **No** data disclosure, credential capture, or code execution. The "Connect" path fails safely.

## Impact

- Spoofed, trusted-looking Bluetooth pairing notifications on nearby devices.
- Sustained notification spam / nuisance denial-of-service against everyone in BLE range.
- A believable, branded prompt that *could* serve as a social-engineering lure.
- Requires physical proximity; not remotely exploitable.

## Root cause & recommended mitigations

**Root cause:** anti-spoofing/blocking state keyed only on the BLE MAC address (secondarily model ID), combined with weak short-window deduplication. Since the MAC is attacker-controlled, blocking cannot be enforced persistently.

**Mitigations for the platform:**

1. Identify devices using **MAC-independent** signals (GATT service/characteristic fingerprint, timing, other observable traits), not the MAC alone.
2. Require valid key/identity verification **before** showing high-trust notifications.
3. Enforce MAC-independent **rate limiting** and stronger **deduplication** for similar advertisements within a time window.
4. Give users per-model/category control to mute Fast Pair notifications.

**For users:**

- Don't tap "Connect" on unexpected pairing notifications.
- Turn off Bluetooth when not in use.
- Adjust preferences under *Settings -> Google -> Devices & sharing -> Devices*.

## Related work & novelty note

To my knowledge, the specific behavior documented here — GMS's Fast Pair anti-spoofing / notification-blocking state being keyed to the BLE MAC address and reset by MAC rotation on Android 15/16 — is not written up as a named public finding. I make **no claim of being "first."** The broader BLE / Fast Pair notification-spam space is well explored (e.g. Flipper Zero BLE spam, the `Bluetooth-LE-Spam` Android app, and WillyJL's / jb0x168's analyses), and Google classified this report as a known-class nuisance (*Infeasible*), which suggests the behavior is already understood on their side. The value here is a clean, reproducible write-up on current Android 15/16 + GMS versions, done under responsible disclosure.

This is also **distinct from WhisperPair** (Black Hat Asia 2026), a separate and higher-severity Fast Pair flaw on the **accessory (Provider) side** — accessories accepting pairing requests when not in pairing mode, enabling forced pairing / keystroke injection. This write-up concerns the **phone (GMS/Seeker) side** and is availability / spoofing-level only.

## Disclosure timeline

- **9 Dec 2026** — Reported privately to Google VRP (Mobile VRP), Issue 595063905.
- **9 Dec 2026** — Google classified it as *Infeasible*: availability/nuisance impact, no confidentiality/integrity impact on user data, below reward threshold.
- This write-up is published afterward for defensive/educational value. All testing was done on the author's own devices.

## References

- Google Fast Pair developer documentation — developers.google.com/nearby/fast-pair
- Bluetooth Core Specification (GATT, LE Advertising) — bluetooth.com
- CWE-290 (Authentication Bypass by Spoofing), CWE-345, CWE-799 — cwe.mitre.org
- WhisperPair (distinct, accessory-side Fast Pair flaw) — Black Hat Asia 2026
