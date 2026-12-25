<div align="center">

# CHARGEX Platform

**Interactive 3D Apple Accessories E-Commerce, Loyalty Club & Server-Verified Web Arcade**

[![Live Demo](https://img.shields.io/badge/Live_Demo-www.chargexx.tech-0A8CFA?style=for-the-badge&logo=vercel&logoColor=white)](https://www.chargexx.tech)
[![PRD](https://img.shields.io/badge/Architecture_%26_PRD-Read_Document-1E293B?style=for-the-badge&logo=markdown&logoColor=white)](./PRD.md)
[![Español](https://img.shields.io/badge/Idioma-Leer_en_Español-0F172A?style=for-the-badge)](./README.es.md)

![Next.js](https://img.shields.io/badge/Next.js-16.5-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript)
![Three.js](https://img.shields.io/badge/Three.js_%2F_R3F-WebGL_PBR-049EF4?style=flat-square&logo=threedotjs)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Cloud_Sync-3ECF8E?style=flat-square&logo=supabase)
![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=flat-square&logo=sqlite)
![Tests](https://img.shields.io/badge/Automated_Tests-52_Passing-22C55E?style=flat-square)

</div>

---

> **Production Showcase Notice:** This repository hosts the public overview, visual showcase, and [Product Requirements Document (PRD)](./PRD.md) for **CHARGEX**. Because the platform is actively operating in production at **[www.chargexx.tech](https://www.chargexx.tech)**, the source code is kept private for operational security and is available for live technical walkthroughs during interviews.

---

## Visual Preview

<table>
  <tr>
    <td width="72%" valign="top">
      <strong>Desktop (1440×900) — Real-Time 3D PBR Showcase</strong><br/><br/>
      <img src="./assets/desktop-hero.png" alt="CHARGEX Desktop 3D Hero Showcase" />
    </td>
    <td width="28%" valign="top">
      <strong>Mobile (390×844) — Adaptive Layout</strong><br/><br/>
      <img src="./assets/mobile-hero.png" alt="CHARGEX Mobile Adaptive Layout" />
    </td>
  </tr>
</table>

---

## Overview

**CHARGEX** is a full-stack e-commerce and customer retention platform built for Apple ecosystem accessories (AirPods Pro 2, 20W USB-C Chargers, Braided USB-C Cables, and MagSafe Power Banks). It blends real-time 3D product visualization with native web gamification, community tasks, atomic discount coupon redemptions, and direct WhatsApp Business checkout handoff.

---

## Key Features & Engineering Highlights

### 1. Real-Time 3D Product Showcase & Performance Engineering
- **PBR WebGL Pipeline (`Three.js` + `React Three Fiber` + `Drei` + `GSAP`):** Custom lighting studio, articulated AirPods Pro 2 lid & earbud choreography, interactive product switching, and smooth camera control.
- **Deferred Bundle & Progressive Enhancement:** `ProductCanvas` is dynamically loaded (`next/dynamic`, `ssr: false`) to keep WebGL/Three.js out of the initial critical bundle, rendering a crisp static visual immediately on SSR/first paint and serving a lightweight zero-GL path on Android devices.
- **Resource & Motion Discipline:** Secondary `.glb` models load strictly on demand, `requestAnimationFrame` pauses automatically via `IntersectionObserver` + `visibilitychange` when off-screen, and full `prefers-reduced-motion` support adjusts animations and demand-based rendering.

### 2. Custom Authentication & Security Architecture
- **Hardened Credentials:** Native `scrypt` password derivation with per-user salts, constant-time comparisons (`timingSafeEqual`), and single-use recovery codes.
- **Stateless + Stateful Hybrid Sessions:** HMAC-SHA256 signed cookies (`HttpOnly`, `SameSite=Lax`) backed by session revocation tables, origin/referer validation, and server-side rate limiting.
- **HTTP Hardening:** Security response headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) and zero known dependency vulnerabilities (`npm audit`).

### 3. Server-Verified Arcade Minigames (Anti-Cheat)
- Three native HTML5 Canvas arcade games (**Core Link**, **Neon Survive**, and **Slope**) with progressive multi-level difficulty.
- **Deterministic Replay Validation:** Instead of trusting client-reported scores, the backend replays and validates submitted input traces against seeded game rules before crediting points to the user ledger.

### 4. Multi-Device Store Sync, Rewards & Admin Console
- **Hybrid Persistence (`SQLite WAL` + `Supabase`):** Fast local transactional guarantees (atomic coupon debits, concurrency-safe daily task slots) synced to Supabase PostgreSQL & Storage for cross-device / serverless continuity.
- **Live Admin Panel:** Real-time catalog price & WhatsApp number editor, multi-photo task evidence moderation, and coupon lifecycle tracking (`active` → `used` / `cancelled` with automatic point refunds).

---

## High-Level Architecture

```mermaid
flowchart LR
  User["Browser (Desktop / Mobile)"] --> Next["Next.js 16 App Router (SSR + API Routes)"]
  Next --> Three["Dynamic 3D Scene (Three.js / R3F / GSAP)"]
  Next --> Arcade["Canvas Arcade Engines (Core Link / Neon / Slope)"]
  Next --> Auth["Auth & Anti-Cheat Core (scrypt / HMAC / Replays)"]
  Auth --> SQLite["SQLite WAL (Atomic Ledger & Limits)"]
  Auth --> Supabase["Supabase (Postgres Cloud Sync & Evidence Storage)"]
  User --> WA["WhatsApp Business Checkout Handoff"]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Framework** | Next.js 16 (App Router), React 19, TypeScript (`strict: true`), Modular CSS |
| **3D Graphics & Motion** | Three.js, React Three Fiber, Drei, GSAP (`ScrollTrigger`, `@gsap/react`) |
| **Backend & Persistence** | Next.js Route Handlers (Node.js runtime), SQLite (`better-sqlite3`), Supabase (PostgreSQL + Storage) |
| **Security & SEO** | `scrypt`, HMAC-SHA256, Origin/Referer validation, HTTP Security Headers, Dynamic `robots.ts` & `sitemap.ts` |
| **Testing & CI/CD** | Node Native Test Runner (`node --test`, 52 tests), ESLint 10, TypeScript Typecheck, GitHub Actions, Vercel |

---

## Quality & Verification Standards

- **52 Automated Tests (`node --test`):** Covering auth concurrency, recovery code rotation, deterministic game replay verification, coupon overspend prevention under parallel processes, daily task slot locking, cross-container wallet hydration, and origin validation.
- **Continuous Integration:** Automated GitHub Actions pipeline executing `npm ci`, `eslint`, `tsc --noEmit`, `npm test`, and production `next build` on every push.
- **Responsive QA:** Verified with zero horizontal overflow (`scrollWidth <= clientWidth`) across `1440×900`, `390×844`, and `320×640`.

---

## Documentation

- **[Product Requirements Document (PRD.md)](./PRD.md):** Full functional specification, role permissions, database ER diagram, API architecture, and security model.
- **[Versión en Español (README.es.md)](./README.es.md)**

---

## Author

Built and maintained by **JhonanF** — [GitHub Profile](https://github.com/JhonanF) · [Live Site](https://www.chargexx.tech)
