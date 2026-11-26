# Claude Code: configuración y skills

Copia de respaldo de las skills propias y de la configuración de Claude Code.

## Contenido

- `skills/`: skills instaladas en `~/.claude/skills/` (agent-reach, arena, duel, founder-*, ig-*, job-*, search, etc.).
- `settings.json`: permisos, plugins activados, marketplaces extra y preferencias. No contiene credenciales.
- `plugins/installed_plugins.json` y `plugins/known_marketplaces.json`: lista de plugins instalados y de sus marketplaces (repos de GitHub).
- `ponytail-modes/` y `ponytail-statusline.ps1`: configuración del modo ponytail.

## Qué NO está incluido (a propósito)

- Credenciales y tokens (`.credentials.json`, `.claude.json`, `keys.env`, tokens de Google).
- Historial, transcripciones de sesiones (`projects/`, `history.jsonl`) y cachés.
- Datos personales: `skills/config.yaml` (CV, teléfono, email). Usa `config.yaml.example` como plantilla.
- El CV en PDF (`skills/resources/`).
- El código de los plugins de terceros (cache de 176 MB). Se reinstalan desde sus marketplaces.

## Restaurar

1. Copia `skills/` a `~/.claude/skills/`.
2. Copia `settings.json` a `~/.claude/settings.json`.
3. Para cada skill con `config.yaml.example`, crea su `config.yaml` a partir de la plantilla y rellénalo.
4. Crea `~/.config/claude-skills/keys.env` con tus propias claves para las skills que las necesiten (search, etc.).
5. Reinstala los plugins listados en `plugins/installed_plugins.json` desde sus marketplaces. Son repos públicos de GitHub:
   - marketing-skills: coreyhaines31/marketingskills
   - codex: openai/codex-plugin-cc
   - ponytail: DietrichGebert/ponytail
   - claude-seo: AgriciDaniel/claude-seo
   - financial-analysis, equity-research, market-researcher, model-builder, earnings-reviewer: anthropics/financial-services
   - taste-skill: Leonxlnx/taste-skill
   - gsap-skills: greensock/gsap-skills
   - designlang: Manavarya09/design-extract
   - agent-skills: addyosmani/agent-skills
   - claude-dashboard: nodestudioai/claude-dashboard
