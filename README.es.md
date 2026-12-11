# replica-all

Una skill de Claude Code, `/replica-all`, que ejecuta las once skills `replica-*` en orden fijo, al estilo de [`app-pipeline`](https://github.com/Quiet115/app-pipeline): una fase por vez, con puntos de control entre ellas.

```
recon → architect → design → build → backend → test → diff → entrepreneur → brand → launch → deploy
```

## Requisitos

Esta skill solo dirige el trabajo. Las once skills `replica-*` **no están incluidas** y hay que instalarlas aparte. Si falta alguna, la skill lo dice y hace esa fase a mano.

## Qué hace

- Carga cada skill solo en su fase.
- Guarda el avance en `replica/ALL.md` para retomar en otra sesión con `/replica-all`.
- Dos tipos de control: aclaración cuando un hallazgo cambia el rumbo, y pausa tras cada fase (continuar, guardar y parar, o cambiar algo).
- Lee `AGENTS.md` y `CLAUDE.md` antes de empezar; si fijan plataforma o lenguaje, mandan sobre los valores por defecto web de `replica-*`.
- Revisión de huecos al cerrar cada fase y bucle de paridad (máximo dos vueltas).
- Sala limpia: reconstruye funciones y flujos, nunca código, recursos, textos, fuentes, logos ni música ajenos.
- Nada exterior (publicar, desplegar, dominios, cobros, cuentas, mensajes, instalar) sin un sí explícito en el chat.
- Termina con `replica/RESUMEN.md`.

## Instalación

Copia `skills/replica-all` en `~/.claude/skills/` y escribe `/replica-all`. Solo se ejecuta cuando la escribes.

## Licencia

MIT, ver [LICENSE](LICENSE).
