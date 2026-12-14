# auditoria-skills

> **English summary.** A pre-installation security audit protocol for Claude Code skills, MCP servers and GitHub repositories. Before you install anything new, the agent runs 9 critical checks (original upstream vs. fork, author history, typosquatting, README vs. actual code, obfuscated code, clean configs such as `.mcp.json` / `CLAUDE.md` / CI workflows, proportional permissions, unjustified `sudo`, community reputation) and, in full mode, 11 more (organic stars, real contributors, pinned dependencies, `enableAllProjectMcpServers` disabled — CVE-2025-59536, VirusTotal on binaries, suspicious external IPs, `SECURITY.md`…). It ends with a risk level (LOW / MEDIUM / HIGH / CRITICAL), lets the user decide, and keeps a local history of every audit. It never installs anything itself. Install: copy `auditoria-skills/` into `~/.claude/skills/`. The protocol is written in Spanish; Claude follows it in any language. MIT licensed.

---

Protocolo de auditoría de seguridad **pre-instalación** para skills de Claude Code, servidores MCP y repositorios de GitHub. Se activa antes de instalar algo nuevo, para detectar malware, typosquatting o repos maliciosos antes de que toquen tu sistema.

Complementa a herramientas de protección en runtime (como mcp-sentinel, que vigila después de instalar): esta skill actúa **antes**.

## Qué hace

### Paso 0 — Historial
Antes de nada revisa `~/.claude/security/SKILLS-DASHBOARD.md`. Si la skill ya se auditó antes, te dice cuándo y con qué resultado, y pregunta si quieres repetir. Si el dashboard no existe, lo crea con plantilla vacía.

### Modo Rápido — 9 checks críticos
Si falla cualquiera, la auditoría se detiene ahí y el veredicto es RECHAZADA:

1. **Repo original** — compara contra la fuente oficial. Detecta forks/copias haciéndose pasar por el original.
2. **Historial del autor** — cuenta con +30 días, repos previos, actividad real. Cuentas recién creadas = bandera roja.
3. **Sin typosquatting** — nombre comparado letra a letra contra el proyecto legítimo.
4. **README vs código real** — si el README promete funciones que el código no tiene, es señal de fraude.
5. **Sin código ofuscado** — busca `eval()`, `exec()`, base64, strings sospechosas.
6. **Configs limpias** — `.mcp.json`, `CLAUDE.md`, workflows sin `curl`/`wget`/`bash -c` a dominios raros.
7. **Permisos proporcionales** — lo que pide debe coincidir con lo que hace.
8. **Sin sudo injustificado** — si pide admin sin razón técnica clara, rechazo inmediato.
9. **Reputación comunitaria** — busca denuncias previas en Reddit, Issues, X/Twitter.

### Modo Completo — 11 checks adicionales
Commits reales, estrellas orgánicas, issues con conversación técnica, contributors verificables, dependencias sin versiones flotantes, `enableAllProjectMcpServers` desactivado (CVE-2025-59536), binarios limpios en VirusTotal, sin IPs externas sospechosas, presencia en fuentes oficiales del ecosistema, permisos de Copilot y `SECURITY.md`.

### Decisión final y dashboard
Resumen ejecutivo con nivel de riesgo (BAJO/MEDIO/ALTO/CRÍTICO). El usuario decide: ✅ INSTALAR / ❌ RECHAZAR / ⏸ PENDIENTE. Después actualiza el dashboard automáticamente, con registro histórico de todas las auditorías y de las skills instaladas.

## Instalación

1. Copia la carpeta `auditoria-skills/` a `~/.claude/skills/`:

   ```bash
   mkdir -p ~/.claude/skills
   cp -R auditoria-skills ~/.claude/skills/
   ```

2. Reinicia la sesión de Claude Code (o abre conversación nueva) — detecta las skills disponibles al arrancar.

3. Invócala pidiendo "audita este repo" o "revisa si esto es seguro antes de instalar", o con `/auditar-skill` si configuras el slash command.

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
