# ESTADO_PLANTGUARD.md — copia de seguridad del estado (28-nov-2026)

> Foto del estado de PlantGuard Pro para que **cualquier sesión nueva arranque sabiendo lo importante**.
> No contiene secretos, claves, PINs ni correos. Lo vivo está en Airtable, Vercel, Make y ElevenLabs;
> el detalle técnico de cada cambio está en `handoff.md`. Si esto contradice a la realidad, manda la realidad.

## 1. Qué es PlantGuard
Proyecto agritech científico (cultivo de cannabis/CBD). **No se vende todavía.** Rodrigo A. Díaz Videla es el
único **super administrador**: solo él autoriza cambios en el software. Cada cliente futuro sería administrador
de SU cultivo, con su propio panel y su propio Grow Agent.

## 2. Qué existe y funciona (verificado en producción)
- **Panel admin real** (`plantguard-pro-claude-2-admin`, Vercel Hobby, rama `main`, 9 de 12 funciones):
  Dashboard, Zonas, Ciclos, IPM, Nutrición, Agua, Personal, Dispositivos, Mejoras, Órdenes, Informes IA, Memoria.
  Sin datos inventados: si no hay dato, "Sin datos".
- **Acceso:** PIN. Tres roles: `super` (Rodrigo), `jefe` (jefe de cultivo), `operario` (vista móvil solo de campo).
  Sesión firmada de 30 min. PIN de empleados: solo se guarda su huella (HMAC) en Airtable; el PIN lo emite el super.
- **Grow Agent / Master Grower** (agente conversacional de ElevenLabs, voz "Jarvis 3", LLM de Anthropic):
  autenticado por URL firmada, con guardrail contra inyección de instrucciones. Herramientas (se ejecutan en el
  navegador con la sesión del usuario): `crear_registro`, `actualizar_registro`, `borrar_registro` (pide
  autorización en pantalla), `leer_tabla`, `consultar_clima` (Open-Meteo), `buscar_web`, `leer_pagina`.
  **Nunca debe decir "hecho/guardado/imprimiendo" antes de recibir el ok de la herramienta.**
- **Memoria persistente del Grow Agent:** tabla `Memoria` (diario automático de cada alta/cambio/borrado, notas y
  conversaciones completas). Al empezar cada conversación recibe las últimas 60 anotaciones y las 4 últimas
  conversaciones. Descarga `MEMORIA-GrowAgent.md` desde la vista Memoria.
- **Mejoras:** cualquiera propone; **solo Rodrigo aprueba, con el botón del panel**. Estados: Pendiente →
  Aprobada → En desarrollo → Publicada (solo tras probar y verificar el despliegue READY).
- **Órdenes a equipos físicos:** el agente solo PROPONE (luz, ventilador, calefactor, riego); Rodrigo autoriza en
  la vista Órdenes; la placa (ESP32, carpeta `firmware/la-cueva`) recoge, ejecuta y confirma. Los límites de
  seguridad viven en la placa. **Escrito pero NO probado con hardware.**
- **Informes:** el agente los guarda en la tabla `Informes`; el panel permite ver, imprimir/guardar PDF y descargar.
- **Datos:** Airtable, bases "PlantGuard Operaciones" (panel), "PlantGuard CRM" (interés en el proyecto) y
  "PlantGuard Growmaster". Tablas de Operaciones: Zonas, Sensores, AlertasIPM, AutomationRules, Nutricion,
  PersonalCampo, Ciclos, Drones, Dispositivos, TratamientoAgua, Tareas, Trampas, Liberaciones, Riegos,
  MedicionesAgua, BaseConocimiento, Mejoras, Memoria, Comandos, Informes.

## 3. Piloto en curso
Zona **"La Cueva"** (Granada 18010), interior, 1 m², autofloreciente, inicio previsto 1-dic-2026. Zona y ciclo ya
creados por el agente. Equipo propuesto ~150–300 €. **No hay ningún sensor ni actuador conectado todavía** (no
inventar lecturas). Verificar legalidad de la variedad antes de comprar semilla (decisión de Rodrigo).

## 4. Dos CRM, totalmente independientes (decisión de Rodrigo, 26-nov)
| | PlantGuard | FlowSuite |
|---|---|---|
| Destino | proyecto Vercel `plantguard-crm` → base Airtable "PlantGuard CRM" | `rodrigodiazv-flowsuite-admin` → base "Flowsuite AI Project Hub" |
| Agentes | solo el agente de voz "PlantGuard Pro" | agentes FLOW (ES/EN/DE/IT y el base) |
Reparto en **Make**, escenario "ElevenLabs post-call → CRM por agente" (un solo webhook de ElevenLabs): filtra por
`agent_id`; cualquier otro agente (p. ej. el Grow Agent) no se envía a ningún CRM. Las plataformas siguen
compartidas (Make, ElevenLabs, Vercel, Airtable): **separado = datos y llaves, no APIs nuevas**.

## 5. Pendientes y decisiones de Rodrigo
1. **Token de Airtable propio para plantguard-crm.** Hoy usa el de FlowSuite ("Flowsuite admin") con acceso añadido
   a la base PlantGuard CRM. Crear uno exclusivo y pegarlo él mismo en Vercel; después quitar ese acceso.
2. **Limpieza** de conversaciones de FlowSuite que quedaron en el CRM de PlantGuard (13–14 nov y las 7 repetidas el
   26-nov). Recomendado: borrar de PlantGuard tras reenviarlas a FlowSuite. Irreversible → espera su "sí".
3. **Conversaciones fallidas en Make** (~45, desde el 23-nov; se pueden repetir hasta ~23-dic). Muchas son duplicados
   o del Grow Agent. Repetir solo una por contenido distinto y solo las de PlantGuard.
4. Aprobar o rechazar en la vista Mejoras: "Automatización completa piloto 1 m² La Cueva".
5. Probar en el panel real: voz con la cabecera CSP, clima, búsqueda web, informes, órdenes (con placa).
6. Endurecimiento pendiente (detalle fuera del repositorio): límite de intentos del login (requiere reconectar la
   integración de Vercel o crearlo Rodrigo), PIN de super largo, plan Vercel de pago para uso comercial, copias de
   seguridad periódicas de Airtable, alta de clientes por email (no hay servicio de correo aún).
7. `plantguard-crm` se sirve en producción desde la rama `ccr-ff71731a-8n01bs`, no desde `main`: revisar con calma.
8. Correo `info@flowsuite.ch` para FlowSuite: Airtable no se lo acepta; sin resolver (no afecta a PlantGuard).

## 6. Repositorios
**Activos:** `plantguard-pro-claude-2-admin` (casi todo), `plantguard-crm`, `plantguard-pro-saas-claude-2` (web + gate;
no tocado recientemente). **Entregado, no tocar sin que lo pida:** `Plantguard-Pro-landing`. **Legado/en pausa:**
`Plantguard-Pro-SAAS-for-Cannabis-…-Automation-` (backend nunca desplegado), `plantguard-pro-claude-3` (presentación
a inversores, estado por confirmar). **Eliminado por Rodrigo:** `plantguard-pro-saas-1.0`.
**Ajeno pero compartido:** `Flowsuite-AI-Agents` aloja el único paquete de ~119 skills de marketing (no duplicar).

## 7. Reglas de trabajo (de Rodrigo, no negociables)
- Español de España, **trato de usted**, llamarle "Rodrigo" o "señor". Nunca tutear ni voseo.
- **Nunca** mostrar en el chat secretos, claves, PINs, su correo personal ni teléfonos. Los secretos se entregan por
  Gmail; nunca pegarlos en repositorios.
- Explicar en lenguaje simple. Antes de un cambio grande/visual en algo publicado: mostrar antes/después y pedir "sí".
- Un cambio por commit. Tras cada push: comprobar el despliegue en **READY** y que el **SHA** es el correcto.
- Máximo **12 funciones** en Vercel Hobby (hoy 9): contar `api/` antes de añadir una.
- Graphify antes que grep; leer solo lo necesario; actualizar `handoff.md` y la memoria al acabar cada tarea.
- No reescribir autoría ni hacer force-push por el aviso "Unverified" de GitHub (cosmético).
- Nunca inventar datos de sensores ni "Conectado" si no hay hardware.

## 8. Errores reales que NO se repiten (resumen)
1. Mostrar secretos o el correo en el chat. 2. Tutear. 3. Datos inventados en el panel. 4. Pasar de 12 funciones.
5. Dar algo por terminado sin verificar el despliegue. 6. Redesplegar un ID equivocado (comprobar SHA).
7. Construir a mano lo que la plataforma ya trae. 8. Reescribir autoría por el hook de "Unverified".
9. El agente de voz anunció resultados antes de ejecutar herramientas ("hecho", "imprimiendo"): verificar siempre en
   Airtable lo que afirme. 10. Actualizar un escenario de Make lo deja **desactivado**: reactivarlo y probar.
11. Un módulo HTTP de Make sin sus tres opciones obligatorias falla en validación. 12. Un token de Airtable puede ser
    válido y aun así sin acceso a una base (error 403): comprobar permisos de base y de alcance.
13. Una herramienta de ElevenLabs con lista cerrada de tablas impide usar tablas nuevas: actualizar la lista.

## 9. Dónde vive cada cosa
- **Memoria global de Rodrigo:** `/root/.claude/CLAUDE.md` (se carga en todas las sesiones).
- **Memoria de proyecto:** `handoff.md`, `CLAUDE.md` y este archivo, en `plantguard-pro-claude-2-admin`.
- **Memoria del Grow Agent:** tabla `Memoria` de Airtable.
- **Skills propias de PlantGuard:** en el repositorio del panel (`.claude/skills/`).
- **Despliegue:** Vercel (equipo de Rodrigo). **Automatización:** Make. **Voz:** ElevenLabs.
