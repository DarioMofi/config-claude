# Estado del Proyecto & Sesión

## Objetivo General
- Configuración personal de Claude Code versionada (se instala con install.ps1 / install.sh), coordinada con Antigravity mediante Estado.md.

## Worktrees
- Ninguno

## Trabajo en curso

### Rama: master
- **Objetivo**: Mantener la configuración sin choques entre plugins y skills.
- **Agente**: Claude
- **Cambio**: Referencias a skills corregidas (`vercel:shadcn` ya no existe en vercel 0.56; `improve-codebase-architecture` solo lo invoca el usuario) y regla de commits sin autoría de agente en CLAUDE.md.
- **Commit / Archivos**: skills/ui-styling/SKILL.md, commands/architecture-review.md, README.md, CLAUDE.md, Estado.md.
- **Bloqueos**: Ninguno.
- **Próximo paso**: Registrar los nombres de equipo (COMPUTERNAME) en Worktrees cuando el usuario los defina; pegar las secciones compartidas (Estado.md, Git worktree, commits) en la configuración de Antigravity; con la cuenta nueva de Claude, subir gis-exp y normativa-urb a claude.ai.
