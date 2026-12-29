---
status: proposed
date: 2026-12-29
superseded-by:
---

# ADR 0126: Only the sign-in window presents itself as an Android tablet

## Context

A custom User-Agent (Settings > General) counts for every start of the session browser, also in the background, and has to be typed by hand. Some people want to sign in as an Android tablet without looking up its User-Agent.

## Decision

A switch below the User-Agent field. While it is on, the visible sign-in window sends the User-Agent of an Android tablet, built for the engine and version of the chosen browser. It wins over the custom User-Agent there. The browser in the background keeps the custom or the desktop one, because the app needs the desktop web client of Teams. The choice is an empty file beside the browser choice, read each time the window opens, so no restart is needed.

## Consequences

- Only the User-Agent changes. Chromium still names the real system in its client hints (`sec-ch-ua-platform`), and screen size, touch and device registration stay those of the computer.
- The sign-in window also loads Teams with the tablet's User-Agent before it hides.
- Windows signs in through WebView2 and does not have the switch.
