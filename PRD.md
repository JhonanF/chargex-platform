# Product Requirements Document (PRD) · CHARGEX Platform

| Metadata | Detalle |
| :--- | :--- |
| **Proyecto** | CHARGEX E-Commerce & Interactive 3D Experience |
| **Versión** | 1.0.0 (Production Ready) |
| **Fecha de emisión** | 2026-10-23 |
| **Estado** | Aprobado / Implementado |
| **Stack Principal** | Next.js 16 (App Router), React 19, TypeScript (Strict), Three.js / React Three Fiber, GSAP, SQLite (`better-sqlite3`), Tailwind CSS |
| **Mercado Objetivo** | Perú (Moneda: PEN / S/.) · Accesorios y periféricos compatibles con el ecosistema Apple |

---

## 1. Visión Ejecutiva y Objetivos del Producto

### 1.1 Visión del Producto
CHARGEX redefine la experiencia de compra de accesorios de alta gama (audio, carga y conectividad) combinando una vitrina 3D interactiva de calidad cinematográfica, gamificación web nativa (minijuegos arcade en tiempo real), misiones comunitarias en redes sociales y un sistema de recompensas escalonado con cierre de ventas directo vía WhatsApp Business.

### 1.2 Objetivos de Negocio
1. **Diferenciación y Conversión:** Reducir la fricción de compra mediante visualización interactiva 3D con PBR (Physically Based Rendering) que incrementa la confianza en la calidad física del producto.
2. **Adquisición Viral y Retención (Gamificación):** Incentivar el tráfico recurrente mediante minijuegos arcade diarios que otorgan puntos canjeables por descuentos reales.
3. **Crecimiento Orgánico (Social Tasks):** Fomentar la difusión en comunidades de WhatsApp mediante un sistema de verificación de tareas comunitarias con recompensas diarias escalonadas.
4. **Cierre de Ventas Directo y Confiable:** Automatizar la generación de cupones de descuento criptográficamente únicos que se integran en un solo clic con la API de WhatsApp, garantizando márgenes mínimos de rentabilidad por producto.

---

## 2. Roles de Usuario y Permisos

```mermaid
graph TD
    User([Visitante Anónimo]) -->|Navega catálogo / 3D / Prueba juegos| Guest[Visitante]
    Guest -->|Registro / Login| Customer[Cliente Registrado]
    Customer -->|Juega con registro de puntos| Games[Minijuegos Arcade]
    Customer -->|Sube capturas de difusión| Tasks[Misiones Comunitarias]
    Customer -->|Canjea puntos por cupones| Coupons[Billetera de Descuentos]
    Customer -->|Comparte código de referido| Referrals[Red de Referidos]
    Customer -->|Promovido vía CLI / Script| Admin[Administrador]
    Admin -->|Revisión de evidencias| AdminPanel[Panel de Gestión]
    Admin -->|Aprobación de compras| PointsLedger[Libro Contable de Puntos]
```

### 2.1 Visitante (Guest)
- Explora la landing page interactiva con el visor 3D de productos y carruseles.
- Consulta especificaciones técnicas y precios de lista.
- Prueba los minijuegos en modo demostración (sin acumulación de saldo de puntos persistente).
- Accede a las pantallas de autenticación (`/ingresar`, `/registro`, `/recuperar`).

### 2.2 Cliente Registrado (`customer`)
- Acumula y consulta su saldo oficial de puntos CHARGEX en tiempo real.
- Supera niveles en los 3 minijuegos arcade con registro de progreso diario.
- Participa en el ciclo diario (24h) de tareas comunitarias de WhatsApp enviando capturas de evidencia.
- Canjea puntos por cupones de descuento exclusivos con tope de seguridad por producto.
- Genera y comparte su enlace de referido único (`CX...`).
- Envía pedidos estructurados a WhatsApp con código de cupón validado.

### 2.3 Administrador (`admin`)
- Acceso exclusivo y aislado mediante `/admin/ingresar` y `/admin`.
- Auditoría global de métricas: total de usuarios, puntos en circulación, solicitudes pendientes.
- Aprobación o rechazo con observaciones de evidencias de tareas comunitarias subidas por usuarios.
- Registro y aprobación de compras realizadas por referidos, asignando puntos al recomendador.
- Gestión de la configuración dinámica del sitio (enlace oficial del grupo de difusión de WhatsApp).
- Inspección binaria segura de imágenes de comprobantes sin riesgos de ejecución arbitraria.

---

## 3. Catálogo de Productos y Reglas Financieras

El catálogo cuenta con 4 productos estratégicos. Se establecen precios de venta al público (PVP) y márgenes de descuento estrictos para evitar pérdidas operativas:

| ID Producto | Nombre Comercial | Categoría | Precio Regular (PVP) | Precio Mínimo Permitido | Descuento Máximo | Puntos Requeridos (Rango) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `airpods` | AirPods Pro 2 | Audio | **S/ 80.00** | S/ 60.00 | S/ 20.00 | 100 pts (S/5) a 350 pts (S/20) |
| `powerbank` | Power Bank Magnético MagSafe | Power Banks | **S/ 70.00** | S/ 55.00 | S/ 15.00 | 70 pts (S/3) a 280 pts (S/15) |
| `charger` | Cargador USB-C 20W Fast Charge | Cargadores | **S/ 40.00** | S/ 25.00 | S/ 15.00 | 70 pts (S/3) a 280 pts (S/15) |
| `cable` | Cable USB-C Trenzado de Alta Resistencia | Cables | **S/ 25.00** | S/ 15.00 | S/ 10.00 | 50 pts (S/2) a 220 pts (S/10) |

### 3.1 Estructura Escalonada de Cupones por Producto
Cada producto cuenta con 5 ofertas preconfiguradas en [`src/config/rewards.ts`](file:///src/config/rewards.ts):
- **AirPods Pro 2:** S/ 5 (100 pts), S/ 7 (170 pts), S/ 10 (200 pts), S/ 15 (260 pts), S/ 20 (350 pts).
- **Power Bank:** S/ 3 (70 pts), S/ 5 (110 pts), S/ 8 (160 pts), S/ 11 (210 pts), S/ 15 (280 pts).
- **Cargador 20W:** S/ 3 (70 pts), S/ 5 (110 pts), S/ 8 (160 pts), S/ 11 (210 pts), S/ 15 (280 pts).
- **Cable Trenzado:** S/ 2 (50 pts), S/ 4 (90 pts), S/ 6 (130 pts), S/ 8 (170 pts), S/ 10 (220 pts).

---

## 4. Arquitectura de Información y Rutas de la Aplicación

```
/
├── / ................................. Landing principal con Hero 3D, catálogo y beneficios
├── /ingresar ......................... Inicio de sesión de clientes
├── /registro ......................... Registro de nuevos clientes con código de referido opcional
├── /recuperar ........................ Restablecimiento de contraseña mediante código de rescate
├── /mi-cuenta ........................ Dashboard del cliente: puntos, cupones, referidos y tareas
├── /juegos ........................... Hub central de juegos arcade y recompensas diarias
│   └── /juegos/[game] ................ Sala de juego específica (Neon Survive, Core Link, Neon Slope 3D)
├── /tareas ........................... Sistema de tareas de difusión comunitaria en WhatsApp
├── /canjes ........................... Catálogo de cupones y canje de puntos
├── /admin/ingresar ................... Portal de acceso administrativo aislado
└── /admin ............................ Panel de control y auditoría para administradores
```

### 4.1 Endpoints de API (App Router)
- **Autenticación:** `/api/auth/[action]` (`login`, `register`, `recover`, `logout`, `session`).
- **Juegos:** `/api/games` (`GET`: estado de cooldowns y niveles; `POST`: reporte y validación de victorias con anti-cheat).
- **Tareas Comunitarias:** `/api/tasks` (`GET`: slots activos y ciclo de 24h; `POST`: subida multipart con validación de imagen SHA-256).
- **Recompensas:** `/api/rewards` (`GET`: balance y cupones activos; `POST`: canje atómico de puntos por cupón).
- **Administración:** `/api/admin` (`GET`: auditoría completa; `POST`: toma de decisiones sobre tareas y compras de referidos).
- **Evidencias Binarias:** `/api/admin/evidence/[id]` (`GET`: entrega de buffer de imagen con validación de privilegios de admin).

---

## 5. Especificación de Módulos Funcionales

### 5.1 Experiencia 3D y Cinematografía Web (Hero & Showcase)
- **Tecnología:** React Three Fiber (R3F), `@react-three/drei`, Three.js, GSAP ScrollTrigger.
- **Modelos GLTF/GLB:** Optimización geométrica y materiales PBR (albedo, roughness, metalness, normal maps) de AirPods Pro 2, Cargador, Cable y Powerbank.
- **Iluminación Dinámica:** Iluminación multi-foco procedural (Key Light, Rim Light, Fill Light) combinada con halos de partículas y brillo reactivo (`AuraGlow`).
- **Control de Cámara y Timeline:** Interacción fluida mediante GSAP sincronizada con el scroll o controles táctiles/ratón con amortiguación inercial (`damp3`).
- **Rendimiento Móvil:** Detección de dispositivos mediante media queries para reducir el consumo de GPU, limitar DPR (máx. 1.5 en móviles) y deshabilitar post-procesados pesados cuando no sea necesario.

### 5.2 Módulo de Gamificación Arcade
Se integran tres minijuegos con motores físicos personalizados:
1. **Neon Survive (Reflejos):** El jugador controla un orbe en un espacio bidimensional, esquivando proyectiles adversarios y recolectando orbes de energía para generar combos.
2. **Core Link (Precisión):** Lanzamiento de conectores hacia un núcleo rotatorio CHARGEX; el nivel se completa al enlazar todos los pines sin colisiones.
3. **Neon Slope 3D (Velocidad & Física 3D):** Descenso tridimensional procedural por una pista suspendida de neón con rampas de salto, túneles, estrechamientos y obstáculos dinámicos. Motor basado en física por pasos (`slope-engine.ts`, `slope-v2.ts`).

#### Reglas de Puntuación y Seguridad en Juegos
- **Recompensa:** 5 puntos por cada juego completado exitosamente dentro del ciclo de enfriamiento.
- **Cooldown:** 24 horas (`GAME_COOLDOWN_MS = 86,400,000 ms`) por minijuego para evitar granjas de puntos.
- **Validación Anti-Cheat:** El cliente envía la trayectoria o registro de inputs/eventos para validar matemáticamente que la partida no fue falseada antes de otorgar los puntos en el backend (`tests/slope-reference.test.mjs`).

### 5.3 Sistema de Tareas Comunitarias (Viral Loop en WhatsApp)
- **Ciclo:** Ciclos rodantes de 24 horas por usuario gestionados en SQLite.
- **Límite:** 5 slots de grupos por ciclo.
- **Escala de Recompensa Diaria:**
  - Grupo 1: 5 puntos.
  - Grupo 2: 10 puntos.
  - Grupo 3: 15 puntos.
  - Grupo 4: 20 puntos.
  - Grupo 5: 25 puntos.
  - **Máximo diario acumulable:** **75 puntos**.
- **Flujo de Envío:**
  1. El usuario hace clic en el enlace predefinido para compartir en un grupo externo de WhatsApp.
  2. Sube la captura de pantalla (`image/png`, `image/jpeg`, `image/webp`).
  3. El backend calcula el hash SHA-256 de los bytes de la imagen: si el hash ya existe en la base de datos (intento de reutilizar la misma captura), el servidor rechaza la solicitud (`409 Conflict`).
  4. La tarea queda en estado `pending` hasta que un administrador la apruebe.

### 5.4 Sistema de Referidos y Validación de Compras
- **Código de Referido:** Formato alfanumérico único generado al registrarse (`CX` + 12 caracteres hex).
- **Mecanismo:** Un comprador ingresa el código de referido de un amigo al registrarse o en su proceso de compra.
- **Aprobación de Compra:** Para evitar fraudes de auto-referido, el administrador registra y valida el código de pago (`payment_ref`) y el ID del comprador. Una vez confirmada la compra real:
  - El sistema acredita los puntos acordados al usuario referidor.
  - El libro contable de puntos (`points_ledger`) registra el movimiento de forma inmutable.

### 5.5 Flujo de Checkout vía WhatsApp
- Al canjear un cupón en `/canjes` o `/mi-cuenta`, el backend quema los puntos del usuario en una transacción SQLite segura y genera un código de cupón único.
- El botón de compra construye automáticamente un mensaje de WhatsApp enriquecido:
  ```text
  Hola CHARGEX, quiero comprar 1 [Producto] con mi cupón [CODIGO]. 
  Usuario: [nombre]. 
  Precio regular: S/ [X]. 
  Descuento: -S/ [Y]. 
  Total a pagar por el producto: S/ [Z]. 
  Por favor verifica mi cupón y confirma disponibilidad y envío.
  ```
- El administrador valida el cupón en su panel antes de despachar el pedido.

---

## 6. Seguridad y Arquitectura de Persistencia

### 6.1 Base de Datos SQLite (`better-sqlite3`)
Se utiliza una base de datos local SQLite con modo WAL (`Write-Ahead Logging`), llaves foráneas habilitadas y timeout de concurrencia de 5000 ms.

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : has
    USERS ||--o{ ADMIN_REVIEWS : creates
    USERS ||--o{ POINTS_LEDGER : credits
    USERS ||--o{ TASK_SUBMISSIONS : submits
    ADMIN_REVIEWS ||--o| POINTS_LEDGER : generates
    ADMIN_REVIEWS ||--o| TASK_SUBMISSIONS : references

    USERS {
        text id PK
        text username UK
        text password_hash
        text recovery_hash
        text referral_code UK
        int created_at
        text role
    }

    SESSIONS {
        text token_hash PK
        text user_id FK
        int expires_at
    }

    ADMIN_REVIEWS {
        text id PK
        text kind
        text user_id FK
        text buyer_id FK
        text product
        text payment_ref UK
        text details
        blob evidence
        text status
        int points
        int created_at
    }

    POINTS_LEDGER {
        text id PK
        text user_id FK
        text review_id FK
        int points
        int created_at
    }

    TASK_SUBMISSIONS {
        text review_id PK
        text user_id FK
        int cycle_start
        int slot
        text evidence_hash UK
    }
```

### 6.2 Criptografía y Sesiones
- **Hashing de Contraseñas:** Algoritmo `scrypt` con parámetros de alta resistencia (`N: 131072, r: 8, p: 1`) y sal aleatoria única de 16 bytes.
- **Códigos de Rescate:** Códigos de 20 bytes hex agrupados en bloques de 5 caracteres (`XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`). Se almacena únicamente su digest SHA-256. Al recuperarse la cuenta, el código se rota y se revocan todas las sesiones activas.
- **Tokens de Sesión Híbridos:** Tokens opacos con firma HMAC-SHA256 (`token.payload.signature`) con expiración automática de 7 días.
- **Rate Limiting:** Control de concurrencia y limitador de intentos por IP/usuario en tabla `auth_limits` para prevenir ataques de fuerza bruta.

---

## 7. Requisitos No Funcionales (NFR)

1. **Rendimiento Visual (60 FPS):**
   - El bundle 3D debe cargarse de manera asíncrona mediante `React.lazy` / `next/dynamic` y `Suspense`.
   - Texturas optimizadas en formato WebP / KTX2 y geometrías comprimidas.
   - Preservación de la fluidez táctil y scroll sin bloqueos en hilos de interfaz.
2. **Tipado Estricto (Strict TypeScript):**
   - Prohibido el uso de `any`. Toda entidad, estado de juego, contrato de API y componente cuenta con interfaces explícitas.
3. **Resiliencia en Despliegue:**
   - Soporte automático para entornos serverless (como Vercel) mediante almacenamiento en rutas temporales (`/tmp`) y compatibilidad con volúmenes persistentes en producción (`CHARGEX_AUTH_DB`).
   - Semilla automática para la cuenta de administración inicial si no existe registro previo.
4. **Accesibilidad y SEO:**
   - Compatibilidad total con lectores de pantalla, navegación por teclado en formularios y contraste de color accesible según pautas WCAG 2.1 AA.
   - Metadatos OpenGraph y Twitter Cards configurados para productos y landing.

---

## 8. Verificación y Calidad de Código (QA)

El proyecto cuenta con suites de pruebas unitarias y de integración ejecutadas con el test runner nativo de Node.js:

```bash
npm run test
```

### Cobertura de Pruebas:
- `tests/auth.test.mjs`: Registro canónico, hashing scrypt, rotación de claves de recuperación, elevación de privilegios admin y sesiones concurrentes.
- `tests/rewards.test.mjs`: Transacciones atómicas de puntos, generación de cupones y límites por producto.
- `tests/share-tasks.test.mjs`: Ciclos de 24h, deduplicación de hashes de capturas y escala de puntos (5 a 25).
- `tests/games.test.mjs` & `tests/slope-reference.test.mjs`: Validación de dinámicas de juego, replays y prevención de trampas.
- `tests/request-origin.test.mjs`: Seguridad de cabeceras de origen y políticas CORS/Proxy.

---

## 9. Hoja de Ruta (Roadmap) Futura

- **Fase 2 (Próxima):**
  - Notificaciones Web Push para alertar a los usuarios cuando se reinicie su ciclo de 24h en minijuegos y tareas.
  - Integración de pasarela de pago instantánea directa (Yape / Plin QR automatizado) para validar transacciones sin intervención manual del administrador.
- **Fase 3:**
  - Modo multijugador asíncrono o tablas de clasificación globales para el juego *Neon Slope 3D*.
  - Sistema de insignias NFT o coleccionables digitales canjeables por mercancía física exclusiva.
