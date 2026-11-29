# 🧪 Pruebas unitarias y de integración — Quiz_Rush

Este documento describe **qué se prueba, dónde y cómo ejecutarlo**. Complementa a [ARQUITECTURA.md](ARQUITECTURA.md) (diseño del sistema) y a [carga/INFORME.md](carga/INFORME.md) (pruebas de carga).

## 1. Resumen

| Paquete | Tipo | Archivos | Casos (`it`) | ¿Necesita Docker? |
| --- | --- | ---: | ---: | --- |
| `packages/shared` | Unitarias (lógica pura) | 7 | 96 | No |
| `apps/web` | Unitarias | 8 | 33 (+ casos `it.each`) | No* |
| `apps/worker` | Unitarias | 1 | 3 | No |
| `packages/db` | Integración (PostgreSQL real) | 1 | 10 | Sí |
| `apps/realtime` | Integración (Socket.IO + Redis + PostgreSQL) | 4 | 14 | Sí |
| **Total** | | **21** | **156** | |

\* `ai.test.ts` y `gemini.test.ts` importan `@quiz-rush/db`, así que necesitan el cliente de Prisma generado (`npm install` lo genera).

**Herramientas:** [Vitest](https://vitest.dev) para unitarias e integración, Playwright para flujos en navegador (`e2e/`) y k6 / Node para carga (`loadtest/`).

## 2. Cómo ejecutarlas

```bash
# Todo el monorepo (unitarias + integración). Requiere la infraestructura:
npm run infra:up
npm test

# Solo un paquete
npm test -w @quiz-rush/shared
npx vitest run --root packages/shared

# Un archivo concreto, en modo observación
cd packages/shared && npx vitest test/scoring.test.ts
```

- `packages/db` y `apps/realtime` se ejecutan **un archivo tras otro** (`fileParallelism: false`) porque comparten la misma base de datos y el mismo Redis.
- Tienen un tiempo máximo de 60 s por prueba (`testTimeout: 60_000`) y un `test/setup.ts` que prepara el entorno.
- Las pruebas que usan IA funcionan sin claves reales: usan el **modo simulado** (`AI_MOCK=1`) o un `fetch` falso.

## 3. Estrategia

1. **La lógica de negocio vive en `packages/shared` como funciones puras** (puntajes, corrección, validación, progreso). Se prueba sin base de datos ni red, por eso es la parte con más casos y la más rápida (< 2 s).
2. **El servidor es la única autoridad.** Las pruebas de `apps/realtime` levantan el servidor de verdad y conectan clientes Socket.IO reales para comprobar que ningún cliente puede hacer trampa (respuestas fuera de tiempo, ids inventados, tokens falsos).
3. **Las transacciones de dinero virtual se prueban contra PostgreSQL real** (`packages/db`): concurrencia, idempotencia ("la misma partida no se paga dos veces") y saldos.
4. **Seguridad y privacidad en todas las capas:** la versión pública de una pregunta nunca filtra la respuesta, filtro de palabras ofensivas, protección SSRF en la IA (`isPrivateAddress`), fórmulas CSV neutralizadas.

## 4. Detalle por paquete

### 4.1 `packages/shared` — lógica compartida (96 casos)

| Archivo | Qué cubre | Casos |
| --- | --- | ---: |
| `scoring.test.ts` | Puntaje por velocidad (100 % instantáneo → 50 % al final, lineal), puntos dobles / sin puntos, crédito parcial, valores fuera de rango, rachas con tope, escudo. | 13 |
| `game.test.ts` | Corrección de respuestas (única, múltiple, escrita sin tildes/mayúsculas, encuestas), la versión pública no filtra la correcta, mensajes y momentos destacados, PIN de 6 dígitos, apodos y avatares. | 12 |
| `validation.test.ts` | Publicación automática (cuándo un quiz es publicable), cambio de tipo de pregunta, normalización de texto y slugs, filtro de groserías (leetspeak, separadores, problema Scunthorpe), filtros de la Biblioteca, media bayesiana y tendencia. | 20 |
| `phase4.test.ts` | Los tipos nuevos (ordenar, emparejar, deslizador, pin, completar, nube de palabras, abierta, dibujo), modos de juego (equipos, supervivencia, carrera, jefe, torneo, territorio) y power-ups (50/50 nunca oculta la correcta). | 17 |
| `progress.test.ts` | Curva de niveles y rangos, recompensas y topes de XP, logros, misiones deterministas, fechas por zona horaria (Bogotá, UTC−5), ligas, pase de temporada, avatar y tienda, repaso espaciado SM-2, aventura. | 20 |
| `phase6.test.ts` | Importar/exportar CSV (ida y vuelta, encabezados en inglés, filas con error, fórmulas neutralizadas), salida del generador con IA, plantillas, códigos de clase y certificados. | 8 |
| `phase7.test.ts` | Códigos de club, filtro de lenguaje en clubes, amigos y presencia, invitaciones (máx. 20 amigos), suscripción push, tamaño de texto (accesibilidad). | 6 |

### 4.2 `apps/web` — aplicación web (33 casos)

| Archivo | Qué cubre | Casos |
| --- | --- | ---: |
| `editor-store.test.ts` | Store del editor (Zustand): cambios pendientes, añadir/duplicar/reordenar/eliminar preguntas, autoguardado durante una edición, resolución de conflictos con la versión del servidor. | 8 |
| `cache.test.ts` | Caché en Redis: carga solo lo que falta, una sola carga por clave con muchas peticiones simultáneas, invalidación de fichas y búsquedas. | 5 |
| `phase8.test.ts` | Caché de páginas para visitantes sin sesión, IP de confianza (`x-real-ip` sobre `X-Forwarded-For`), etiquetas de métricas sin una serie por recurso. | 7 |
| `ai.test.ts` | Bloqueo de direcciones privadas (SSRF), limpieza de HTML, generación y moderación en modo simulado. | 3 + `it.each` |
| `gemini.test.ts` | Proveedor Gemini: JSON validado, rechazo por esquema o seguridad, cupo agotado (429 → `AI_BUSY`), cambio al siguiente modelo si uno está saturado. | 5 |
| `push.test.ts` | Envío de notificaciones push en el idioma de cada persona y limpieza de suscripciones caducadas. | 2 |
| `i18n.test.ts` | Español e inglés tienen las mismas claves y hay textos para todos los modos y power-ups. | 2 |
| `public-namespaces.test.ts` | La lista de textos de las páginas públicas está al día. | 1 |

### 4.3 `apps/worker` — trabajos en segundo plano (3 casos)

| Archivo | Qué cubre | Casos |
| --- | --- | ---: |
| `runner.test.ts` | Llama a `/api/internal/jobs/<nombre>` con el secreto, un error HTTP lanza para que BullMQ reintente, la moderación tiene más tiempo. | 3 |

### 4.4 `packages/db` — integración con PostgreSQL (10 casos)

| Archivo | Qué cubre | Casos |
| --- | --- | ---: |
| `progress.test.ts` | Recompensa por partida en una sola transacción, idempotencia, partidas simultáneas sin pisar la XP, racha diaria, misiones, tienda (sin saldo / compra doble), avatar, pase de temporada, cierre semanal de ligas, repaso espaciado. | 10 |

### 4.5 `apps/realtime` — integración del tiempo real (14 casos)

| Archivo | Qué cubre | Casos |
| --- | --- | ---: |
| `game-flow.test.ts` | Partida clásica completa con el servidor como autoridad; el anfitrión expulsa jugadores y bloquea la sala. | 2 |
| `phase4.test.ts` | Tipos de pregunta en vivo, modos (supervivencia, jefe, equipos y conquista, carrera, torneo) y power-ups. | 7 |
| `duel.test.ts` | Duelo 1 contra 1: emparejamiento, código de amigo, RushBot si nadie aparece, sin token no se juega. | 4 |
| `failover.test.ts` | Varias instancias comparten partida y otra instancia retoma el reloj si la primera cae. | 1 |

## 5. Resultados de referencia

Ejecución del 29/11/2026 (Node 22, sin Docker):

| Paquete | Resultado |
| --- | --- |
| `packages/shared` | ✅ 7 archivos · 96 pruebas pasadas (≈1,5 s) |
| `apps/worker` | ✅ 1 archivo · 3 pruebas pasadas |
| `apps/web` | ✅ 6 archivos · 25 pruebas pasadas; `ai.test.ts` y `gemini.test.ts` necesitan el cliente de Prisma generado |
| `packages/db`, `apps/realtime` | Requieren `npm run infra:up` (PostgreSQL + Redis) |

## 6. Otras pruebas del proyecto

- **Pruebas de humo** (`scripts/smoke-phase*.mjs`): recorren la API real por fases y limpian lo que crean.
- **Navegador** (`e2e/`): Playwright con capturas y auditoría de accesibilidad (axe).
- **Carga** (`scripts/loadtest-game.mjs`, `loadtest/`): 2.000 jugadores en una partida y 10.000 personas en la Biblioteca. Ver [carga/INFORME.md](carga/INFORME.md).

## 7. Cómo añadir una prueba

1. Crea `test/<tema>.test.ts` en el paquete correspondiente (Vitest los encuentra con `test/**/*.test.ts`).
2. Si es lógica pura, ponla en `packages/shared` y pruébala ahí: es lo más rápido.
3. Nombra los casos en español describiendo el comportamiento esperado (`it('la misma partida no se paga dos veces', …)`).
4. Ejecuta `npm test -w <paquete>` y `npm run typecheck` antes de abrir el pull request.
