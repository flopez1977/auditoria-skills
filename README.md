# auditoria-skills

> **English summary.** An admission gate for new capabilities in your Claude Code setup: skills, MCP servers, Claude Code mods (plugins with `modules` in `hooks/hooks.json`) and GitHub repositories. Before you install anything, the agent (1) runs 9 critical security checks (original upstream vs. fork, author history, typosquatting, README vs. actual code, obfuscated code, malicious commands in `.mcp.json` / `CLAUDE.md` / CI workflows, proportional permissions, unjustified `sudo`, community reputation) plus 11 more in full mode (organic stars, real contributors, pinned dependencies, `enableAllProjectMcpServers` disabled — CVE-2025-59536, VirusTotal on binaries…), with a dedicated block for mods, which run inside Claude Code without a sandbox and can approve tool calls above permission rules and hooks; (2) checks how it fits with what you already have installed (overlap, conflicts, real benefit, cost); and (3) recommends one of five decisions — install, adapt, extract a fragment, register as a tool, or discard — through an explicit rule table. Every finding carries its level of proof (FACT / EVIDENCE / INFERENCE). You decide; the skill never installs anything and keeps a local history of every audit. Install: copy `auditoria-skills/` into `~/.claude/skills/`. The protocol is written in Spanish; Claude follows it in any language. MIT licensed.

---

Puerta de admisión de capacidades nuevas para Claude Code: skills, servidores MCP, **mods** de Claude Code (plugins con `modules` en `hooks/hooks.json`) y repositorios de GitHub. Antes de instalar nada, revisa que sea seguro, mira si encaja con lo que ya tienes y te recomienda qué hacer con ello. **No instala nada**: la decisión es tuya.

```
EVALUAR (seguridad)  →  CONTRASTAR (qué tienes ya)  →  ENCAJAR  →  RECOMENDAR una decisión
```

Complementa a las herramientas de protección en runtime (como mcp-sentinel, que vigila después de instalar): esta skill actúa **antes**.

## Qué hace

### Fase 0 — Historial
Revisa `~/.claude/security/SKILLS-DASHBOARD.md`. Si el candidato ya se auditó, te dice cuándo y con qué resultado, y pregunta si quieres repetir. Si el dashboard no existe, lo crea con plantilla vacía.

### Fase 1 — Ficha del candidato
Tipo, origen, autor, licencia («sin licencia» también es un dato), qué dice que hace, qué efectos declara (lectura, escritura local, red, acciones externas, instalación) y qué dependencias y costes trae.

### Fase 2 — Seguridad

**Modo Rápido, 9 checks críticos.** Si falla cualquiera, la auditoría se detiene y la recomendación es descartar:

1. **Repo original**: compara contra la fuente oficial. Detecta forks/copias haciéndose pasar por el original.
2. **Historial del autor**: cuenta con +30 días, repos previos, actividad real. Cuentas recién creadas = bandera roja.
3. **Sin typosquatting**: nombre comparado letra a letra contra el proyecto legítimo.
4. **README vs código real**: si el README promete funciones que el código no tiene, es señal de fraude.
5. **Sin código ofuscado**: busca `eval()`, `exec()`, base64, strings sospechosas.
6. **Configs limpias**: `.mcp.json`, `CLAUDE.md`, workflows sin `curl`/`wget`/`bash -c` a dominios raros.
7. **Permisos proporcionales**: lo que pide debe coincidir con lo que hace.
8. **Sin sudo injustificado**: si pide admin sin razón técnica clara, rechazo inmediato.
9. **Reputación comunitaria**: busca denuncias previas en Reddit, Issues, X/Twitter.

**Bloque de mods.** Un mod es código que corre dentro de Claude Code, con tus permisos y sin sandbox, y puede aprobar llamadas por encima de las reglas de permisos y de los hooks. Si el plugin trae `modules`, se revisa qué eventos escucha y qué llama antes de nada, con una tabla de FALLA / ADVERTENCIA / PASA.

**Modo Completo, 11 checks adicionales.** Commits reales, estrellas orgánicas, issues con conversación técnica, contributors verificables, dependencias sin versiones flotantes, `enableAllProjectMcpServers` desactivado (CVE-2025-59536), binarios limpios en VirusTotal, sin IPs externas sospechosas, presencia en fuentes oficiales del ecosistema, permisos de Copilot y `SECURITY.md`.

### Fase 3 — Encaje con lo que ya tienes
Que algo sea seguro no significa que haya que instalarlo. Diez preguntas: qué aporta, si ya tienes esa capacidad, con qué se solapa, si choca con tus reglas (`CLAUDE.md`), si mejora algo de verdad, si hace falta entero o solo una parte, qué coste y mantenimiento trae y quién lo usaría. La popularidad (estrellas, viralidad) no cuenta como argumento.

### Fase 4 — Recomendación
Una tabla de reglas lleva a una de cinco decisiones: **instalar completa**, **adaptar**, **extraer un fragmento**, **registrar como herramienta** o **descartar** (o pendiente, si falta información). Cada conclusión importante lleva su nivel de prueba: HECHO (comprobado en el propio código), EVIDENCIA (fuente externa citada) o INFERENCIA. Un check que no se pudo comprobar sale como «no verificable», nunca como superado.

### Dashboard
Tras tu decisión, registra la auditoría en el dashboard: historial de todo lo evaluado y tabla de lo instalado (solo cuando la instalación se ha hecho de verdad).

## Instalación

1. Copia la carpeta `auditoria-skills/` a `~/.claude/skills/`:

   ```bash
   mkdir -p ~/.claude/skills
   cp -R auditoria-skills ~/.claude/skills/
   ```

2. Reinicia la sesión de Claude Code (o abre conversación nueva) — detecta las skills disponibles al arrancar.

3. Invócala pidiendo "audita este repo", "revisa si esto es seguro antes de instalar" o "¿me conviene instalar esto?", o con `/auditar-skill`.

Si vienes de la versión 1, tu dashboard sigue valiendo: las filas antiguas no se reescriben y la skill explica la equivalencia de vocabulario.

## Estructura

```
.
├── auditoria-skills/
│   └── SKILL.md   ← el protocolo completo
├── LICENSE
└── SECURITY.md
```

## Licencia

MIT — ver [`LICENSE`](LICENSE).
