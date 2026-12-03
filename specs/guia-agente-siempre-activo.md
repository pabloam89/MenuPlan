# Lola frente a la guía del «agente siempre activo» (Monid)

ANÁLISIS (3 dic 2026). Se cruza Lola, tal como está en `staging`, con la guía
pública *How to Build an Always-On Personal AI Agent: The Full Guide*
(Monid, autor Shawn Esquivel, actualizada el 2 dic 2026):
<https://monid.ai/blog/guides/always-on-personal-ai-agent>. Llegó por un post
de LinkedIn que la vende como «ingeniería inversa de Grok Bot, Instinct, Poke y
demás agentes personales». Se leyeron sus 14 apartados enteros. Aquí va un
resumen con nuestras palabras, no el texto: la guía es de Monid y conviene
releerla en el enlace.

Ojo con el sesgo: Monid vende una pasarela de herramientas, y la guía empuja
su producto (apartado 7) y el de Vercel (AI SDK, Chat SDK, Sandbox, Schedules).

## Qué dice la guía, en una línea por apartado

| # | Apartado | Idea |
|---|---|---|
| 1 | Modelo mental | Un agente es un modelo dentro de un arnés: bucle, contexto, herramientas y memoria. El contexto largo se degrada («context rot»). |
| 2 | Bucle | Pensar, llamar herramienta, leer el resultado, y repetir hasta que no haya más llamadas, con un tope de pasos. |
| 3 | Orquestador y ejecutores | Un modelo fuerte planifica y reparte el trabajo entre subagentes con contexto limpio. Los modelos baratos hacen el trabajo de fondo. |
| 4 | Interfaz | No construir el chat desde cero. Responder con tarjetas, no solo con texto. Toda acción hacia fuera, con aprobación. |
| 5 | Canales | iMessage (Linq, Photon), WhatsApp, Telegram, Slack… Cada identidad de canal apunta a un solo usuario. iMessage no tiene botones. |
| 6 | Ordenador | Navegador en la nube (Browser Use, Browserbase) y sandbox (E2B, Vercel Sandbox). Un sandbox por usuario y sin secretos de producción. |
| 7 | Objetivos y herramientas | Dar al agente un objetivo y muchas herramientas, no un guion. Monid como catálogo de pago por uso, con tope de coste. |
| 8 | Proactividad | Tareas programadas con un objetivo fijo («rutinas» en Grok Bot). Si no hay nada útil que decir, contestan «NOTHING» y no se envía nada. Ejemplo de lo que sale mal: Instinct y sus mensajes de Black Friday. |
| 9 | Memoria | Ficheros de texto (`SOUL`, `USER`, `MEMORY`, notas diarias) con un tope de tamaño. Se guardan lecciones, no transcripciones. Se inyecta un índice pequeño y el resto se busca. Memoria separada por usuario. |
| 10 | Soñar | Un trabajo nocturno con un modelo barato junta lo repetido, tira lo viejo, sube lo importante a la memoria fija y deja registro de los cambios (`DREAMS.md`). |
| 11 | Plan por fases | 1 bucle web, 2 memoria, 3 herramientas y ordenador, 4 tarjetas y aprobación, 5 canales, 6 rutinas y sueño, 7 endurecer. |
| 12 | Lista de producción | Seguridad (aprobación, lo que llega de fuera no da órdenes, firmas de webhooks), coste (topes de pasos y de gasto, cerrar sesiones), calidad (recortar salidas, memoria con tope, registro por turno) y respeto (tope diario de mensajes proactivos, «pausa» fácil, el usuario ve y corrige lo que se recuerda de él). |
| 13 | Skill | `npx skills add monid-ai/skills -s always-on-agent` monta un proyecto Next.js por fases. No nos sirve: Lola ya existe. |
| 14 | Fuentes | Unos 40 enlaces: xAI (Grok Bot), OpenClaw, Devin, Poke, Instinct, Vercel, Anthropic… |

## Dónde está Lola en cada uno

Estado: **tiene**, **a medias** o **no tiene**.

| # | Estado | Lo que hay | Lo que falta |
|---|---|---|---|
| 2 Bucle | tiene | `api/_bot/agente.js`: Sonnet 5 con Opus 5.5 de reserva, tope de 10 llamadas por turno (`MAX_LLAMADAS_TURNO`) y caché del prompt. | — |
| 3 Orquestador | a medias | Router Haiku (`router.js`, solo en staging) y ayudantes baratos (`significado.js`, `traducir.js`). | Subagentes de verdad. Hoy no hacen falta: un turno de Lola es corto. |
| 4 Interfaz | tiene | Botones de Telegram (`botones.js`), enlace a la pantalla de la app desde cada herramienta, y `supervisor.js` frena lo que quita protección (alergias, quitar a alguien). | `pasar_a_mercadona` actúa sin confirmar. Solo crea una lista y no paga, pero la guía pide aprobar toda acción hacia fuera. |
| 5 Canales | a medias | Telegram en vivo. La identidad ya apunta a un usuario y a una casa (`bot_identities`, `enlace.js`, `chats.js`). `CANALES` ya incluye `whatsapp`. | El adaptador de WhatsApp. Plan en `plan-bot-mensajeria.md`, fases 3-4. |
| 6 Ordenador | a medias | Playwright en Hetzner para la lista de Mercadona (`scripts/mercadona-trabajador.mjs`), sin acceso a la base y con sesiones cifradas. | Navegador en la nube: no hace falta mientras Hetzner aguante. El trabajador corre con `chromiumSandbox: false`. |
| 7 Objetivos | tiene | Unas 43 herramientas propias y un solo prompt (`conocimiento.md`). Lo que tiene que cumplirse siempre está en código a propósito (regla `lola`). | Herramientas de fuera (tipo Monid): no aportan a un menú semanal. |
| 8 Proactividad | a medias | `pg_cron` llama a `/api/bot/recordatorios`: recordatorios que la familia aceptó y aviso de la víspera. `vispera.js` calla si no hay nada que preparar, con una regla fija. | Rutinas con objetivo («¿hacemos el menú?», «¿paso la lista?») que decidan si hablar, más el tope diario y la pausa de la lista 12. Choca con la regla actual «nunca escribe primero sin permiso»: tendría que ser algo que la familia activa. |
| 9 Memoria | tiene | Conversación reciente (`memoria.js`: 16 turnos o 3 días) y la «ficha de la casa», con tope de unos 450 tokens, inyectada cada turno (`ficha.js`). Señales que pasan a gustos (`aprender.js`). Es memoria por casa y en tablas, más ordenada que los ficheros de la guía. | Que la familia vea y corrija lo que Lola sabe de ella (lista 12, respeto). |
| 10 Soñar | a medias | De noche: las señales se debilitan con el tiempo (`senal-decaer`), las señales se convierten en gustos (`aprender.js`) y se purgan datos viejos. Todo con reglas, sin modelo. | El **analista nocturno** con modelo, ya planeado en `ficha-de-la-casa.md` (apartado 9), con salida tabulada. Es lo que la guía llama soñar. |
| 12 Endurecer | tiene | 100 mensajes al mes por casa (`uso.js`), tokens en `bot_usage` y `llm_usage`, vigía cada 15 min con canario, evals con presupuesto. | — |

## Qué sacamos

1. **La base ya está.** Bucle, herramientas, memoria por casa, topes y
   vigilancia ya existen, y en algunos puntos (memoria en tablas, garantías en
   código) Lola va por delante de la guía.
2. **Lo que falta es lo que hace que un agente parezca vivo**: que hable
   primero cuando toca (8) y que de noche aprenda algo mejor que una regla (10).
   Los dos ya tienen sitio en nuestros planes.
3. **Orden propuesto:**
   - **Rutinas que la familia activa**, por ejemplo la propuesta del menú el
     jueves o la lista el sábado. Cada una decide si hablar y calla si no hay
     nada útil, con tope diario y «pausa». Va sobre el cron que ya existe.
     Pide cambiar la regla de proactividad de `plan-bot-mensajeria.md`.
   - **Analista nocturno** con Haiku, según `ficha-de-la-casa.md` §9: lee la
     semana, propone cambios tabulados a la ficha y deja un registro de cada
     cambio.
   - **«¿Qué sabes de mí?»**: Lola enseña la ficha y deja corregirla.
   - **Confirmar antes de `pasar_a_mercadona`**, o dejarlo así de forma
     explícita porque solo crea una lista.
   - **WhatsApp**, cuando lo anterior funcione: es el canal que más usuarios
     traería, pero cuesta dinero y pide una cuenta de empresa con Meta.
4. **Lo que no:** subagentes, navegador en la nube, pasarela de herramientas
   (Monid) ni la skill de andamiaje. Hoy no resuelven ningún problema de Lola.
