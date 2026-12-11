---
name: replica-all
description: Director que encadena las once skills replica-* en orden fijo (recon, architect, design, build, backend, test, diff, entrepreneur, brand, launch, deploy), al estilo de app-pipeline. Una fase por vez, con puntos de control entre ellas, y guarda el avance en replica/ALL.md para retomar en otra sesión. Solo se usa cuando el usuario escribe /replica-all.
disable-model-invocation: true
---

# replica-all

Versión corta de `app-pipeline` para el recorrido `replica-*`. Orquesta las skills existentes; no las reemplaza. Cada fase carga **solo** su skill, justo antes de empezarla, y termina con un punto de control. Habla con el usuario en español.

Orden fijo:

| # | Fase | Skill | Resultado principal |
| --- | --- | --- | --- |
| 1 | Reconocimiento | `replica-recon` | `replica/recon.md`, `replica/features.csv` |
| 2 | Arquitectura | `replica-architect` | `replica/architecture.md` |
| 3 | Diseño | `replica-design` | `replica/design/` |
| 4 | Construcción | `replica-build` | app, `replica/build-log.md` |
| 5 | Backend | `replica-backend` | `replica/backend.md` |
| 6 | Pruebas | `replica-test` | `replica/test-plan.md`, `replica/bugs.md` |
| 7 | Paridad | `replica-diff` | `replica/parity.md` |
| 8 | Mejoras | `replica-entrepreneur` | `replica/fixes.md`, `replica/feedback.md` |
| 9 | Marca | `replica-brand` | `replica/brand.md` |
| 10 | Lanzamiento | `replica-launch` | `replica/launch/` |
| 11 | Despliegue | `replica-deploy` | `replica/deploy.md` |

## Reglas fijas

1. **Una fase por vez.** Nunca encadenes fases por tu cuenta ni trabajes en silencio mucho rato: aplica los dos puntos de control de abajo.
2. **El estado vive en `replica/ALL.md`.** Al empezar, búscalo en la carpeta del proyecto. Si existe, di en una línea dónde se quedó y retoma en la primera fase sin terminar. Si no, créalo con la tabla de arriba (fase, estado, fecha, archivos) y tres secciones: **Decisiones**, **Huecos** y **Pendientes**.
3. **Qué app se replica.** Sin app de referencia no hay fase 1. Si el mensaje del usuario no la dice, pregúntala junto con la carpeta del proyecto, en una sola tanda de máximo 4 preguntas. Después pregunta solo lo que cambie lo que harás; lo trivial se decide y se anota en Decisiones.
4. **Las preferencias del usuario mandan sobre los valores por defecto.** Antes de la fase 1 lee `AGENTS.md` y `CLAUDE.md` del proyecto y de sus carpetas superiores. Si fijan plataforma, lenguaje o tipo de interfaz, no los preguntes ni los cambies. Las skills `replica-*` suponen una web SaaS (Next.js, base de datos gestionada, Stripe, dominio): de ellas se usa el método, no esa pila. Si el entregable es una app instalable, `launch` produce ficha y textos en documentos (no una web como producto) y `deploy` es empaquetado, firma, SHA-256 y guía de instalación.
5. **Sala limpia.** Se reconstruyen funciones y flujos, nunca código, recursos, textos, fuentes, logos ni música ajenos. Aunque sea "para mí solo".
6. **Saltar es válido, ocultarlo no.** `backend` se omite si la app no tiene cuentas, nube ni cobros; `launch` y `deploy` se reducen o se omiten si es de uso personal. Márcalo "omitida" con el motivo. Una fase que no puedas completar queda "parcial" o "no se pudo", con lo que haría falta.
7. **Solo cuenta lo ejecutado.** Di que algo funciona o está probado solo si ejecutaste una comprobación real. Si no, "sin comprobar" y el motivo.
8. **Si falta una skill `replica-*`**, dilo al empezar esa fase y haz el trabajo a mano siguiendo su nombre, sin fingir que la ejecutaste.
9. **Lo exterior nunca sin un sí explícito en el chat.** `brand`, `launch` y `deploy` lo preparan todo, pero no ejecutan: publicar o desplegar, subir una release, cambiar visibilidad de un repositorio, comprar o conectar dominios, DNS, cobros reales o Stripe en modo vivo, crear cuentas o claves, enviar mensajes en nombre del usuario, instalar en sus dispositivos. Las comprobaciones de nombres, marcas y dominios se hacen con búsqueda pública y quedan "por verificar" con fecha. Sin testimonios ni cifras inventadas.
10. **Commits y push permitidos.** Un commit pequeño al cerrar cada fase y push al remoto que el proyecto ya tenga. Nunca `--force`, ni reescribir historial publicado, ni secretos, `.env` o archivos del usuario. Sin ninguna línea de atribución a Claude ni a Anthropic en commits, PRs ni documentos del producto. No cambies el autor de git. Si el remoto es público y el código es privado, no hagas push y avísalo.
11. **Haz lo más posible en línea.** Subagentes solo para barridos amplios o decisiones difíciles, y solo si el usuario ya los tiene configurados.

## Puntos de control

Se registran en `replica/ALL.md` (Decisiones) con fecha y respuesta.

### Control 1 · Aclaración

Se activa en cualquier momento de una fase cuando aparece un hallazgo que cambia el rumbo, un problema que no puedes resolver solo, una ambigüedad con caminos que dan resultados distintos o un riesgo legal, de seguridad o de datos. Para el trabajo, agrupa las dudas (hasta 4) en **una tanda** con `AskUserQuestion`: cada pregunta cita el caso concreto, da 2 a 4 opciones con su consecuencia y pone tu recomendación primero. No preguntes lo trivial ni lo ya decidido; si dudas, mira si el otro camino es caro de deshacer, y si lo es, pregunta. Si la respuesta cambia fases anteriores, márcalas "a revisar".

### Control 2 · Pausa

Al terminar **cada fase**, y cada ~3 pantallas o hito dentro de `build` y `test`. Antes, enseña algo que revisar: capturas, el resumen de pruebas, la tabla de paridad. Luego pregunta con `AskUserQuestion`:

1. **Continuar** con la siguiente fase (di cuál y cuánto trabajo supone: poco, medio o mucho).
2. **Pausar y guardar:** actualiza `replica/ALL.md` (estado, siguiente paso, Pendientes) y termina con "Para seguir, abre una sesión nueva y di `/replica-all`".
3. **Cambiar algo** antes de seguir (se anota como decisión).

Si el usuario no contesta o dice "para", haz la opción 2. No continúes en silencio.

## Bucle de paridad

Si en la fase 7 faltan funciones obligatorias, vuelve a la fase 4 (y a la 6 para probar lo corregido) con la lista de lo que falta. Máximo dos vueltas; lo que siga faltando pasa al informe final. La fase 8 añade mejoras a `features.csv`: si son obligatorias para el lanzamiento, también entran en el bucle.

## Revisión de huecos

Al cerrar cada fase, antes del Control 2, responde cada pregunta con "cubierto" (y dónde), "hueco" o "no aplica" (y por qué), y anota los huecos en `replica/ALL.md` con estado abierto o cerrado. Un hueco que bloquea la fase siguiente o es caro de arreglar después va al Control 1.

| Fase | Preguntas |
| --- | --- |
| 1 Recon | ¿Funciones ocultas o de pago? ¿Formatos de entrada y salida? ¿Estados vacío y de error? ¿Atajos y accesibilidad? |
| 2 Arquitectura | ¿Un módulo por función obligatoria? ¿Datos versionados y con migraciones? ¿Autoguardado? ¿Pila acorde con `AGENTS.md`? |
| 3 Diseño | ¿Todos los estados de cada componente? ¿Contraste verificado con `contrast.py`? ¿Teclado y lector de pantalla? ¿Recursos propios y no de la original? |
| 4 Construcción | ¿Vacío, carga y error en cada pantalla? ¿Textos en recursos? ¿Archivos corruptos? ¿`features.csv` al día? |
| 5 Backend | ¿Cuentas, permisos y secretos fuera del código? ¿Lista de seguridad marcada? ¿Plazos de integraciones externas anotados? |
| 6 Pruebas | ¿Casos límite? ¿Probado con teclado? ¿Cada bug con su commit? ¿Qué quedó sin probar? |
| 7 Paridad | ¿Algo "parcial" sin nota? ¿Regresiones? ¿Obligatorias que faltan? |
| 8 Mejoras | ¿Cada mejora con cita real y enlace? ¿Cabe en el alcance? ¿Ángulo diferencial claro? |
| 9 Marca | ¿Comprobaciones hechas con fecha o "por verificar"? ¿Barrido `sweep.py` limpio? ¿Logo útil en tamaño de icono? |
| 10 Lanzamiento | ¿Cada afirmación demostrable? ¿Límites de ficha validados con `listing.py`? ¿Privacidad y términos? |
| 11 Despliegue | ¿Preflight completo? ¿Copia de seguridad y vuelta atrás? ¿Qué falta de tu OK? |

## Al terminar la fase 11

Escribe `replica/RESUMEN.md` y enséñalo: qué se hizo y cómo probarlo; estado por fase (hecha, parcial, omitida, no se pudo, con motivo); qué se verificó y qué no; **pendiente de tu OK** con el paso exacto de cada cosa preparada sin ejecutar; decisiones y supuestos; commits (rama y hash).

## Al retomar en otra sesión

Lee `replica/ALL.md`, di en una línea dónde se quedó, enseña los Pendientes y lanza primero el Control 1 con las dudas abiertas, si las hay. Después propón la fase siguiente con el Control 2. No releas todo el proyecto.

## Si el usuario cambia de idea

Si cambia la app de referencia o la plataforma, anótalo como decisión, marca "a revisar" las fases afectadas (casi siempre 1, 2 y 3) y vuelve a la primera. No rehagas lo que no cambia.
