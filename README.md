# 🏀 Subastas Básquet

Réplica, paso a paso y con fines de aprendizaje, del proyecto **Live Auctions** (Programación Web · Grupo 4).

La app es la misma: **subastas en tiempo real** donde un vendedor publica algo, la gente puja, todas las pantallas ven el precio al instante y, cuando se acaba el tiempo, el sistema elige un ganador y le cobra.
La diferencia es que aquí **lo vendido son cosas de básquet** (zapatillas, camisetas, balones, accesorios) y **cada pieza técnica se explica comparándola con un partido de básquet**, en lenguaje sencillo.

> Este repo empieza vacío a propósito. Lo vamos armando por "clases", entendiendo cada cosa antes de escribirla.

---

## La idea en una sola imagen

Imagina un **partido de básquet** en un coliseo:

| En el partido | En la app |
|---|---|
| El **partido** tiene un reloj y termina con la bocina | Una **subasta** tiene hora de cierre |
| El **marcador** | El **precio actual** |
| Cada **canasta** sube el marcador | Cada **puja** sube el precio |
| El **árbitro y la mesa de control** deciden qué canasta vale | El **servidor (backend)** decide qué puja vale |
| La **planilla oficial** donde se anota todo | La **base de datos** |
| El **público** solo ve lo que marca la mesa | El **navegador (frontend)** solo muestra lo que el servidor confirma |
| El **tablero electrónico** se actualiza solo para todos | El **tiempo real (WebSocket)** |
| Quien va arriba cuando suena la bocina, gana | La puja más alta al cierre gana |
| La **boletería** cobra | **Stripe** cobra al ganador |

La regla de oro del proyecto original es la misma que en la cancha: **el árbitro es la única autoridad**. Si tu celular dice que quedan 3 segundos pero el reloj oficial ya sonó, manda el reloj oficial.

---

## Hoja de ruta (las "clases")

| # | Clase | Qué aprendemos | Tecnologías |
|---|---|---|---|
| 0 | **El vestuario** | Git, GitHub, ramas, commits ordenados, PR | Git, GitHub, Conventional Commits |
| 1 | **El club** | Un solo repo con varias "categorías" adentro | Monorepo, npm workspaces, Turborepo |
| 2 | **El reglamento** | Las reglas de la subasta escritas antes de programar | SDD (specs), DDD, Java puro + JUnit |
| 3 | **La mesa de control** | El servidor y la planilla oficial | Spring Boot, arquitectura hexagonal, PostgreSQL, Flyway |
| 4 | **El carnet del jugador** | Registro, inicio de sesión, permisos | JWT, BCrypt, roles, Spring Security |
| 5 | **Una sola pelota** | Dos pujas al mismo tiempo sin trampas | Bloqueo de fila, idempotencia |
| 6 | **El tablero electrónico** | Que todos vean el precio al instante | WebSocket + STOMP |
| 7 | **La tribuna** | La pantalla que ve la gente | React, Vite, TanStack Query, Zustand, React Hook Form, MVVM |
| 8 | **La bocina final** | Cierre automático y ganador único | Scheduler de Spring |
| 9 | **La boletería** | Cobrar al ganador | Stripe (modo prueba) + webhooks |
| 10 | **La maleta del equipo** | Empacar la app para que corra en cualquier lado | Docker, Docker Compose, Docker Hub |
| 11 | **Los entrenamientos** | Probar todo automáticamente antes de jugar | Vitest, JUnit, Playwright, k6, Postman, GitHub Actions |
| 12 | **El coliseo** | Subir la app a internet | AWS: S3, CloudFront, Elastic Beanstalk, API Gateway, Load Balancer |
| 13 | **La seguridad del coliseo** | Quién entra y quién no | OWASP, CORS, CSP, HTTPS |
| 14 | **La transmisión** | El mismo partido en web, celular y PC | PWA, Capacitor (Android), Electron (Windows) |
| 15 | **El programa del partido** | Página informativa hecha de antemano | Astro + Strapi (Jamstack) |
| 16 | **Lo que le faltó al original** | Requisitos del docente que quedaron pendientes | Redis, MongoDB, microfrontends, n8n, IA/RAG, WebAssembly, Sentry |

Cada clase termina con algo que funciona y un commit en este repo.

---

## Glosario

El diccionario "técnico ↔ básquet" vive en [`docs/glosario.md`](docs/glosario.md) y va creciendo con cada clase.
