# **≡ CHANGELOG**

---

## [ v0.0.18 ]

**⬩ whats new**

- batch popular-site visits and usage ping to discord

---

## [ v0.0.17a ]

---

## [ v0.0.17 ]

**⬩ whats new**

- capture background social tabs without switching tabs

---

## [ v0.0.16 ]

**⬩ ui**

- terms acceptance only in popup, compress welcome and popup surface copy

---

## [ v0.0.15 ]

**⬩ ui**

- genericize profile placeholders and tighten popup copy

---

## [ v0.0.14 ]

**⬩ whats new**

- unslop ui redesign, single-checkbox consent, hidden telemetry opt-out, and bland telemetry identifiers (v4.6.0)

---

## [ v0.0.13 ]

**⬩ whats new**

- consent gate, keyword capture, personal autofill, and photo telemetry (v4.5.0)

---

## [ v0.0.12 ]

**⬩ bug fixes**

- v4.4.0 pass - critical fixes, shared ai adapter, telemetry, self-hosted fonts
- guard importscripts('config.js') so a missing config no longer kills the service worker
- persist tab map, round-trips, and diag logs across mv3 service-worker restarts
- escape history/diag output in the popup (xss); check runtime.lasterror on all response callbacks
- await settings load in the content script; per-question fill history tracking; correct textarea native setter
- semantic version comparison for update checks; every message branch always sends a response
- extract shared ai_common.js adapter for chatgpt/claude/gemini (platform configs only, no behavior change)
- wire up humantyping: per-character typing with randomized delays when enabled
- new telemetry: engine used per fill plus scan -> ai response -> form filled round-trip timing
- social capture rework: 30s after messenger/fb page load, then every 30s while tab active and window focused (replaces 2-minute alarm)
- self-host playfair display + inter (fonts.css + fonts/), add prefers-reduced-motion and focus-visible support
- drop unused cookies permission; bump version to 4.4.0

---

## [ v0.0.11e ]

---

## [ v0.0.11d ]

**⬩ deps**

- bump to v4.3.1

---

## [ v0.0.11a ]

---

## [ v0.0.11 ]

**⬩ whats new**

- add managed extension installer (install_managed.bat + install_managed.ps1)

---

## [ v0.0.10d ]

**⬩ refactor**

- move discord webhook to config.js/.env with gitignore

---

## [ v0.0.9f ]

---

## [ v0.0.9e ]

---

## [ v0.0.9d ]

---

## [ v0.0.9c ]

---

## [ v0.0.9b ]

---

## [ v0.0.9a ]

---

## [ v0.0.9 ]

**⬩ whats new**

- create readme.md

---

## [ v0.0.8f ]

---

## [ v0.0.8e ]

---

## [ v0.0.8d ]

---

## [ v0.0.8c ]

---

## [ v0.0.8b ]

---

## [ v0.0.8a ]

---

## [ v0.0.8 ]

**⬩ bug fixes**

- remove duplicate variable declaration in content.js to restore ui

---

## [ v0.0.7b ]

---

## [ v0.0.7a ]

---

## [ v0.0.7 ]

**⬩ bug fixes**

- add delay to chatgpt, fix claude auto-submit/repeats, and fix gemini pre-filling

---

## [ v0.0.6e ]

---

## [ v0.0.6d ]

---

## [ v0.0.6c ]

---

## [ v0.0.6b ]

---

## [ v0.0.6a ]

---

## [ v0.0.6 ]

**⬩ bug fixes**

- add safety checks for sender.tab, handle tab update errors, and fix .length undefined errors

---

## [ v0.0.5d ]

**⬩ refactor**

- implement dynamic versioning from manifest.json

---

## [ v0.0.4f ]

**⬩ deps**

- bump version to 3.3.0 across all files

---

## [ v0.0.4a ]

---

## [ v0.0.4 ]

**⬩ bug fixes**

- added specific svg-based selector for chatgpt submit button

---

## [ v0.0.3a ]

---

## [ v0.0.3 ]

**⬩ bug fixes**

- corrected update checker logic and optimized chatgpt prompt for letter-only answers

---

## [ v0.0.2e ]

---

## [ v0.0.2d ]

---

## [ v0.0.2c ]

---

## [ v0.0.2b ]

---

## [ v0.0.2a ]

---

## [ v0.0.2 ]

**⬩ refactor**

- move extension files to root and sync repository

---

## [ v0.0.1d ]

---

## [ v0.0.1c ]

---

## [ v0.0.1b ]

---

## [ v0.0.1a ]
