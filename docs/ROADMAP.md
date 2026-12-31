# Implementation gates
0. Brand and architecture accepted; public repository empty or design documents only.
1. Threat model, license and data boundary review; synthetic fixtures and reproducible test plan. Choose audited/mature crypto library, never invent it. No source reuse before exact license checks.
2. Offline vault and OTP prototypes; synthetic-only interoperability and adversarial testing; verify file recovery and passwords never written in plaintext.
3. Clipboard process: migrate only synthetic Clip Keep history; pin labels, collections, tags, filtering, keyboard, text/image/link actions, staged terminal commands, event-driven OCR; privacy exclusions and performance comparisons.
4. Chrome/Chromium and Firefox extensions, safe autofill and optional encrypted backup sync; separate explicit permissions; origin-binding, negative tests, and conflict recovery.
5. Integrated main UI, all 14 locale catalogs, accessibility/RTL and native COSMIC session; package separately; independent security review and release gate. Install/real vault migration only after explicit acceptance. Never claim total security.
