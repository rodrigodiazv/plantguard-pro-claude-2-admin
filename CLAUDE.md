# CLAUDE.md — plantguard-pro-claude-2-admin

## ⚠️ CARGA INMEDIATA: Error Prevention Skill

**ANTES DE CUALQUIER TAREA**, carga esta skill:
```
/skill plantguard-error-prevention
```

Esta skill documenta 5 errores críticos cometidos el 11 de noviembre de 2026 que NO DEBEN REPETIRSE.

Lee la skill completa en `.claude/skills/plantguard-error-prevention/SKILL.md` para entender:
1. No diagnosticar sin esperar (Vercel tarda 3-5 min)
2. No revertir decisiones arquitectónicas por pánico
3. No debuguear en arquitectura incorrecta
4. Un cambio por commit (no bundlear 3 cambios)
5. Detectar y romper loops de debugging

**Esta es tu guardrail principal para no repetir 5 horas de incompetencia.**

---

## Contexto del Proyecto

Panel de administración para PlantGuard Pro — Sistema de control central de cultivos.

## Protocolo de ahorro (siempre activo)

1. **Modelo justo para cada tarea:** tareas mecánicas → subagentes `haiku`/`sonnet`
2. **Contexto mínimo:** leer solo las líneas necesarias; nada de reescribir archivos enteros
3. **Una sola pasada:** agrupar cambios, probar una vez, un único PR
4. **Respuestas cortas:** sin repetir lo ya dicho
5. **`handoff.md` al día** al terminar cada tarea
6. **Avisar antes de tarea larga** y proponer cambio de modelo para ahorrar

**Sistema:** Autenticación por código de un solo uso, panel centralizado de cultivos, análisis de datos.

---

## 🕷️ GRAPHIFY — Araña inteligente (ahorra -70% tokens)

**REGLA:** Graphify primero, grep/read después.

| Necesitas | Usa | Ahorro |
|---|---|---|
| Dónde está `getPIN` | `graphify_find("getPIN")` | ↓70% |
| Quién llama a `getPIN` | `graphify_callers("getPIN")` | ↓60% |
| Impacto de cambiar archivo | `graphify_impact("archivo.js")` | ↓80% |
| Tests para archivo | `graphify_tests_for("archivo.js")` | ↓50% |

**Ahorro real:** búsqueda de símbolo tarda 1.5k tokens en lugar de 15k tokens (90% menos).

**Usa Graphify para:** símbolos, funciones, dependencias, impacto.
**Usa grep para:** texto literal, comentarios, búsquedas amplias.

---

## 🔒 REGLAS DE MODELO Y SECRETOS (29-nov-2026, no negociables)

1. **Haiku = SOLO LECTURA.** Puede leer, buscar y resumir. NO escribe en Airtable, Make, Vercel ni GitHub, NO toca claves, tokens, APIs ni variables de entorno, NO borra nada. Todo eso lo hace Sonnet u Opus.
2. **Nunca escribir un secreto** (clave, token, PIN, webhook secret) en el chat ni en archivos. Solo se nombra la variable.
3. Si un secreto se expone: rotarlo en TODOS los sitios donde viva (Vercel + Make) y redesplegar.
4. **Verificar antes de afirmar**: no decir "listo/resuelto" sin comprobarlo (deploy READY, ejecución real OK). No concluir que algo "no existe" sin haberlo buscado donde está.
5. Las herramientas que escriben (Vercel env/deploy, Make update/run, Airtable crear/editar/borrar, GitHub push) están en `ask` en `.claude/settings.json`: piden aprobación de Rodrigo cada vez. No pedir que lo quiten.
