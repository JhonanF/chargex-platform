<div align="center">

# CHARGEX Platform

**E-Commerce 3D Interactivo para el Ecosistema Apple, Club de Recompensas y Arcade Web Validado en Servidor**

[![Demo en vivo](https://img.shields.io/badge/Demo_en_vivo-www.chargexx.tech-0A8CFA?style=for-the-badge&logo=vercel&logoColor=white)](https://www.chargexx.tech)
[![PRD](https://img.shields.io/badge/Arquitectura_y_PRD-Leer_Documento-1E293B?style=for-the-badge&logo=markdown&logoColor=white)](./PRD.md)
[![English](https://img.shields.io/badge/Language-Read_in_English-0F172A?style=for-the-badge)](./README.md)

![Next.js](https://img.shields.io/badge/Next.js-16.5-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript)
![Three.js](https://img.shields.io/badge/Three.js_%2F_R3F-WebGL_PBR-049EF4?style=flat-square&logo=threedotjs)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Cloud_Sync-3ECF8E?style=flat-square&logo=supabase)
![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=flat-square&logo=sqlite)
![Tests](https://img.shields.io/badge/Tests_Automatizados-52_Passing-22C55E?style=flat-square)

</div>

---

> **Nota de Portafolio:** Este repositorio presenta la documentación pública, vista previa y [Documento de Requisitos de Producto (PRD)](./PRD.md) de **CHARGEX**. Al tratarse de una plataforma comercial activa en producción (**[www.chargexx.tech](https://www.chargexx.tech)**), el código fuente se mantiene privado por seguridad operativa y está disponible para revisión técnica guiada en entrevistas.

---

## Vista Previa

<table>
  <tr>
    <td width="72%" valign="top">
      <strong>Escritorio (1440×900) — Vitrina 3D PBR en tiempo real</strong><br/><br/>
      <img src="./assets/desktop-hero.png" alt="CHARGEX Desktop 3D Hero Showcase" />
    </td>
    <td width="28%" valign="top">
      <strong>Móvil (390×844) — Diseño adaptable</strong><br/><br/>
      <img src="./assets/mobile-hero.png" alt="CHARGEX Mobile Adaptive Layout" />
    </td>
  </tr>
</table>

---

## Resumen

**CHARGEX** es una plataforma full-stack de e-commerce y fidelización para accesorios del ecosistema Apple (AirPods Pro 2, Cargadores 20W USB-C, Cables USB-C trenzados y Power Banks MagSafe). Integra visualización 3D en tiempo real, gamificación web nativa, tareas comunitarias con evidencia fotográfica, canje atómico de cupones y cierre de pedidos directo por WhatsApp Business.

---

## Funcionalidades Clave e Ingeniería

### 1. Vitrina 3D en Tiempo Real y Optimización de Rendimiento
- **Pipeline WebGL PBR (`Three.js` + `React Three Fiber` + `Drei` + `GSAP`):** iluminación de estudio, coreografía articulada de estuche y auriculares AirPods Pro 2, cambio interactivo de producto y control fluido de cámara.
- **Carga diferida y degradación progresiva:** `ProductCanvas` se importa dinámicamente (`next/dynamic`, `ssr: false`) para mantener Three.js fuera del bundle crítico inicial, mostrando un visual estático nítido desde el primer render y sirviendo una ruta ligera sin WebGL en dispositivos Android.
- **Control de recursos y accesibilidad:** los `.glb` secundarios se descargan solo bajo demanda, `requestAnimationFrame` se pausa automáticamente fuera de viewport (`IntersectionObserver` + `visibilitychange`) y existe soporte completo para `prefers-reduced-motion`.

### 2. Autenticación Propia y Seguridad
- **Credenciales robustas:** derivación de contraseñas con `scrypt` y salt único, comparaciones en tiempo constante (`timingSafeEqual`) y códigos de recuperación de un solo uso.
- **Sesiones híbridas firmadas:** cookies `HttpOnly` firmadas con HMAC-SHA256, tabla de revocación de tokens, validación estricta de `Origin`/`Referer` y rate limiting en servidor.
- **Endurecimiento HTTP:** headers de seguridad (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) y 0 vulnerabilidades conocidas (`npm audit`).

### 3. Minijuegos Arcade con Anti-Cheat en Servidor
- Tres juegos nativos en HTML5 Canvas (**Core Link**, **Neon Survive** y **Slope**) con progresión por niveles.
- **Validación determinista de replays:** el servidor nunca confía en puntajes enviados por el cliente; reproduce y valida la traza de entradas contra la semilla de la partida antes de acreditar puntos.

### 4. Sincronización Multidispositivo, Cupones y Panel Admin
- **Persistencia híbrida (`SQLite WAL` + `Supabase`):** garantías transaccionales locales (débito atómico de puntos, prevención de doble canje o doble envío en paralelo) sincronizadas con Supabase PostgreSQL y Storage.
- **Panel administrativo en vivo:** editor de precios del catálogo y número de WhatsApp en tiempo real, moderación de evidencias multicaptura y gestión completa de cupones.

---

## Arquitectura General

```mermaid
flowchart LR
  User["Navegador (Desktop / Móvil)"] --> Next["Next.js 16 App Router (SSR + API Routes)"]
  Next --> Three["Escena 3D Dinámica (Three.js / R3F / GSAP)"]
  Next --> Arcade["Motores Arcade Canvas (Core Link / Neon / Slope)"]
  Next --> Auth["Core Auth y Anti-Cheat (scrypt / HMAC / Replays)"]
  Auth --> SQLite["SQLite WAL (Ledger Atómico y Límites)"]
  Auth --> Supabase["Supabase (Sync Cloud Postgres y Storage)"]
  User --> WA["Checkout Directo por WhatsApp Business"]
```

---

## Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend & Framework** | Next.js 16 (App Router), React 19, TypeScript (`strict: true`), CSS modular |
| **Gráficos 3D & Animación** | Three.js, React Three Fiber, Drei, GSAP (`ScrollTrigger`, `@gsap/react`) |
| **Backend & Datos** | Next.js Route Handlers (Node.js), SQLite (`better-sqlite3`), Supabase (PostgreSQL + Storage) |
| **Seguridad & SEO** | `scrypt`, HMAC-SHA256, validación Origin/Referer, headers HTTP, `robots.ts` y `sitemap.ts` |
| **Testing & CI/CD** | Node Test Runner (`node --test`, 52 pruebas), ESLint 10, TypeScript, GitHub Actions, Vercel |

---

## Calidad y Validación

- **52 pruebas automatizadas (`node --test`):** autenticación y concurrencia, rotación de códigos de recuperación, verificación determinista de partidas, bloqueo contra sobregiro de puntos en procesos paralelos, tareas diarias y sincronización cross-container.
- **Integración continua:** pipeline en GitHub Actions ejecutando `npm ci`, `eslint`, `tsc --noEmit`, `npm test` y `next build` en cada push.
- **QA Responsive:** verificado sin overflow horizontal (`scrollWidth <= clientWidth`) en `1440×900`, `390×844` y `320×640`.

---

## Documentación

- **[Documento de Requisitos de Producto (PRD.md)](./PRD.md):** especificación funcional completa, roles y permisos, diagrama ER, contratos API y modelo de seguridad.
- **[English Version (README.md)](./README.md)**

---

## Autor

Desarrollado y mantenido por **JhonanF** — [Perfil de GitHub](https://github.com/JhonanF) · [Sitio en vivo](https://www.chargexx.tech)
