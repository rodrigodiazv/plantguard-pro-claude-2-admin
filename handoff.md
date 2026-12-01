# handoff.md — plantguard-pro-claude-2-admin

**Fecha:** 2026-11-19
**Estado:** Panel real conectado a datos de Airtable. `@vercel/blob` actualizado
a 2.4.0 (fix de Copilot, mergeado) para resolver alertas de dependencias.
En producción, deploy OK.

## Qué es esto

El panel de administración real de PlantGuard Pro (`public/dashboard.html`),
protegido por login con PIN (`middleware.js` + `lib/session.js` +
`api/access.js`). Antes del 18-nov era 100% maqueta visual (números fijos en
el HTML). Ahora Dashboard, Zonas, Ciclos, IPM, Nutrición, Personal,
Dispositivos y Agua leen datos reales de Airtable. Growmaster (rutas de
dron + banco de fotos) ya era real desde antes.

**URL de producción:** https://plantguard-pro-claude-2-admin-virid.vercel.app/

## Arquitectura de datos

Base Airtable **"PlantGuard Operaciones"** (`appEoJPsQoVqgRMYi`), tablas:
Zonas, Sensores, AlertasIPM, AutomationRules, Nutricion (+ Ca/Mg/
Micronutrientes), PersonalCampo, Ciclos, Drones, Dispositivos (sensores +
HVAC + calefacción + ventilación + iluminación por espectro + riego +
inyección CO2 + estaciones meteorológicas + drones), TratamientoAgua
(tanque → RO → carbón → salida pura/pH neutro).

**Dónde no hay hardware real todavía**: Drones, TratamientoAgua y la
mayoría de Dispositivos quedan honestamente en "Sin sensor conectado" /
"Pendiente de conectar" — no se inventa ninguna lectura.

## Endpoints (9 funciones serverless — ver nota de límite abajo)

- `api/access.js`, `api/change-pin.js` — login/PIN.
- `api/gm-analyze-photo/index.py`, `api/gm-plan-day/index.py`,
  `api/gm-upload-photo.js` — Growmaster original (rutas de dron, análisis
  de fotos de campo).
- `api/gm-health.py` — salud de la API + chequeo del banco de fotos
  fusionados en un solo endpoint (`{status, photo_bank}`).
- `api/gm-photo-bank.js` — banco de fotos fundacional, servido desde el
  Blob Store **privado** `growmaster-photos` (nunca público). GET sin
  query = lista; GET `?name=<archivo>` = streamea esa foto.
- `api/ops-data.py` — CRUD genérico de todas las tablas: GET (todas, cada
  fila con `_id`), POST `{table, fields}`, PATCH `{table, id, fields}`,
  DELETE `{table, id}`; campos en lista blanca por tabla. POST
  `{action:"ingest", device_id, valor, unidad, tipo_sensor?}` con cabecera
  `X-Ingest-Key` = lectura real de un gateway IoT (marca el equipo
  "Conectado"). La clave se deriva de ADMIN_KEY/ACCESS_SECRET (o env
  `INGEST_KEY`) y se ve solo en el panel: Sistemas → "Mostrar clave".
- `api/gm-chat/index.py` — chat real del Master Grower, llama a la
  Anthropic API con el estado actual de Airtable como contexto. Necesita
  `ANTHROPIC_API_KEY` en Vercel (ya configurada).

## ⚠️ Límite crítico: Vercel Hobby = máximo 12 Serverless Functions

El 18/19-nov tres deploys seguidos fallaron en silencio
(`exceeded_serverless_functions_per_deployment`) porque se agregó un
endpoint por feature sin consolidar. Producción seguía mostrando la
versión vieja mientras el push "parecía" haber andado. Se arregló
fusionando endpoints relacionados (ver arriba). **Antes de agregar un
endpoint nuevo: contar cuántos hay (`find api -name "*.js" -o -name
index.py`) y, si se acerca a 12, fusionar en vez de crear uno nuevo.**
Después de cada push, verificar el `readyState` del deployment — un build
puede completar bien y fallar recién al desplegar.

## Variables de entorno (Vercel)

- `ACCESS_SECRET`, `ADMIN_KEY`, `ADMIN_PIN` — login del panel.
- `AIRTABLE_GROWMASTER_API_KEY` — PAT de Airtable (usado también para
  `AIRTABLE_OPS_BASE_ID`, misma cuenta).
- `AIRTABLE_GROWMASTER_BASE_ID` — base de fotos de campo (Growmaster,
  distinta de "PlantGuard Operaciones").
- `AIRTABLE_OPS_BASE_ID` = `appEoJPsQoVqgRMYi` — base de operaciones.
- `BLOB_READ_WRITE_TOKEN` — Blob Store `growmaster-photos` (privado).
- `ANTHROPIC_API_KEY` — chat real del Master Grower.
- `VERCEL_API_TOKEN`, `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID` — usados por
  `api/change-pin.js` para rotar el PIN vía API de Vercel.

## Edición completa (19-nov-2026)

`public/panel-crud.js`: cualquier `<div class="crud" data-table="…">` es una
tabla real con Añadir / Editar / Borrar. Está en Zonas (zonas, sensores,
tareas), Ciclos, Drones, IPM (alertas, trampas, liberaciones), Nutrición
(fórmulas, riegos), Agua (etapas + mediciones por zona con evaluación pH/EC
contra la fórmula), Dispositivos, Personal (ficha: rol, calificación,
especialidad, zona/tarea asignada, dispositivo de empresa, en turno) y
Growmaster (base de conocimiento). Nueva vista **Sistemas** con un apartado
por sistema (sensores, drones, ventilación, iluminación, climatización/
refrigeración, calefacción, riego, CO2, eléctrico, estación meteorológica).
Vistas aún de ejemplo llevan aviso amarillo. Tablas nuevas en Airtable:
Tareas, Trampas, Liberaciones, Riegos, MedicionesAgua, BaseConocimiento.

## Grow Agent (19-nov-2026)

Botón verde de arriba a la izquierda → panel del Grow Agent
(`public/grow-agent.js`): chat escrito + conversación por voz (reconocimiento y
voz del propio navegador, es-ES; Chrome/Edge/Safari). `api/gm-chat/index.py`
recibe el historial, lee TODAS las tablas de Airtable como contexto y puede
`crear_registro` / `actualizar_registro` (misma lista blanca que el panel,
`growmaster_lib/ops_tables.py`, compartida con ops-data). No borra. Modelo:
env `ANTHROPIC_MODEL` o `claude-sonnet-5-5`, con respaldo a Haiku 4.5 si la
clave no tiene acceso. `vercel.json`: micrófono permitido solo para el propio
sitio. Pendiente (pedido por Rodrigo, después): roles — administrador
general (Rodrigo, todo) vs administradores autorizados (acceso limitado).

## Limpieza total + voz Jarvis (21-nov-2026)

- Vistas que eran maqueta (Germinación, Secado, Informes, Estadísticas,
  Protocolos, Plan, Configuración) ahora son estados vacíos honestos; chats
  de ejemplo, nombres inventados, análisis de fotos simulados, temporizadores
  y modales falsos eliminados. Zonas sin zona por defecto.
- Voz: ElevenLabs, voz diseñada "Master Grower — estilo Jarvis" (id en
  `api/gm-chat/index.py`, env `ELEVENLABS_VOICE_ID` la puede cambiar).
  `POST /api/gm-chat {tts}` devuelve MP3; si falta `ELEVENLABS_API_KEY`
  en Vercel, el panel usa la voz del navegador. `ELEVENLABS_API_KEY` creada por Rodrigo en Vercel (Sensitive,
  Production) el 21-nov-2026. Voz activa: muestra 3 ("estilo Jarvis 3").

## Grow Agent solo voz + asistencia a operarios (21-nov-2026)

- Sin chat escrito: el botón verde (y "Campo · Voz Grow Agent") abre el
  panel y empieza a escuchar; la esfera pausa/reanuda. Se ve la
  transcripción como subtítulos.
- Prompt: atiende a administrador, encargado y operarios (dispositivo IoT de
  empresa); ante incidencias da protocolo paso a paso (seguridad primero) y
  las registra como alerta IPM o tarea para el administrador.
- Cerebro: Anthropic directo (`ANTHROPIC_API_KEY`) y, si falla, Vercel AI
  Gateway por OIDC (sin clave). Estado 21-nov: clave Anthropic inválida
  (401) y AI Gateway pide tarjeta en Vercel → Rodrigo debe hacer una de las
  dos. Voz ElevenLabs OK (200). Diagnóstico: `GET /api/gm-health?keys=1`
  (solo códigos de estado, sin claves).

## Grow Agent = agente conversacional de ElevenLabs (21-nov-2026, idea de Rodrigo)

- Cerebro + voz en ElevenLabs (saldo de ElevenLabs): agente "PlantGuard Grow
  Agent (Master Grower)" (id en `api/gm-chat/index.py`, env
  `ELEVENLABS_AGENT_ID`), LLM claude-sonnet-4-6, voz Jarvis 3, español,
  zona horaria Europe/Zurich. Herramientas cliente `crear_registro` /
  `actualizar_registro` (se ejecutan en el navegador con sesión, vía
  `/api/ops-data`). Prompt con `{{ops_context}}` = datos de Airtable.
- `POST /api/gm-chat {voice_session:true}` → URL firmada + contexto. El
  panel carga `@elevenlabs/client@1.35.0` (jsDelivr) y abre la sesión.
- Ya no depende de la clave de Anthropic ni del AI Gateway.
- Base de conocimiento del cultivo cargada en el agente (21-nov): documento
  de texto "PlantGuard Pro — Base de conocimiento del cultivo (Growmaster)"
  (KB v4 de la web: ciclos, clima/VPD, luz/DLI, plagas, control biológico,
  IPM, patógenos, raíces, nutrición, deficiencias, sustratos, clonación,
  poda, tratamientos, ramas rotas, secado, calidad, normativa CH, GACP/GMP)
  en modo prompt + PlantGuard-Pro-KB-11Labs-VOICE.docx con RAG multilingüe.
- Pendiente: activar autenticación (solo URL firmada) en el agente de
  ElevenLabs para que nadie más pueda usarlo con su saldo.

## Roles y acceso por PIN (22-nov-2026) — paso 1 de la visión de producto

- Tres roles: **super** (Rodrigo, `ADMIN_PIN`), **jefe** (jefe de cultivo) y **operario**.
  Cada empleado tiene su PIN personal (8 caracteres sin ambiguos); en Airtable
  (PersonalCampo) solo se guarda su huella HMAC (`PinHash`) y el nivel (`Acceso`).
  Nunca el PIN. `TienePin` (bool) se expone al panel; `PinHash` nunca sale.
- Cookie `pg2_admin` = `exp.role.uid.name.sig` (lib/session.js, middleware.js,
  growmaster_lib/session_check.py; probado JS = Python = Edge). Las sesiones
  antiguas dejan de valer (hay que volver a entrar).
- Permisos en `growmaster_lib/ops_tables.py` (`can_read`/`can_write`): jefe todo
  salvo personal (solo super); operario lee lo de campo, crea incidencias
  (alertas_ipm, tareas, trampas, mediciones) y solo actualiza tareas.
  El Grow Agent usa la sesión del navegador → hereda los mismos límites.
- `api/ops-data.py`: `GET ?me=1` (quién soy), `POST {action:"set_pin"|"revoke_pin", id,
  acceso}` solo super: el PIN se muestra UNA vez en el panel de Rodrigo (modal en
  Personal → "🔑 Dar acceso (PIN)"). `gm-health?keys=1` ahora exige super.
- `middleware.js`: operario → `/operario.html` (móvil: hablar con el Grow Agent,
  mis tareas, incidencias, foto reducida en el aparato). super/jefe → dashboard.
  `change-pin` y ajustes: solo super. `DELETE /api/access` = salir.
- Funciones Vercel: siguen 9 de 12.
- PENDIENTE: enviar el PIN por email (no hay servicio de correo en el backend;
  hoy lo entrega Rodrigo); paso 2 (solicitudes de mejora con aprobación), paso 3
  (panel por cliente con alta por email) y paso 4 (asistente de configuración
  de equipos). Actualizar prompt del agente ElevenLabs con {{user_name}} /
  {{user_role}} (hacerlo DESPUÉS de que el deploy esté READY).

## Solicitudes de mejora (22-nov-2026) — paso 2 de la visión de producto

- Tabla Airtable `Mejoras` (Titulo, Detalle, Tipo, SolicitadaPor, Rol, Estado, Fecha, NotaRodrigo);
  clave `mejoras` en `ops_tables.py`. Vista "Mejoras" del panel (super y jefe).
- Cualquier rol puede CREAR (también el Grow Agent por voz). El servidor fija
  Estado=Pendiente, SolicitadaPor, Rol y Fecha (el cliente/agente no puede elegirlos).
  Solo el super cambia el estado, y solo con la cabecera `X-Panel-Approval: 1` que
  envían los botones del panel (Aprobar / Rechazar / En desarrollo / Publicada):
  el agente de voz no puede aprobar nada.
- FLUJO DE DESARROLLO: al empezar una sesión en este repo, leer `Mejoras` con
  Estado = "Aprobada" (Airtable MCP, base appEoJPsQoVqgRMYi), proponer el plan a
  Rodrigo, pasar a "En desarrollo" al empezar y a "Publicada" SOLO tras probar,
  desplegar y verificar READY. Nada de código a producción sin aprobación.

## Pendiente / próximos pasos

- Conectar hardware real (sensores, filtros de agua, drones) a
  **Dispositivos** cuando exista — cada uno registra su canal (WiFi,
  Bluetooth/BLE, Zigbee, LoRa, Modbus, MQTT, BACnet, DMX512, MAVLink).
- Sección "Próximos hitos" de Ciclos: se sacó porque era inventada: no hay
  sistema de recordatorios automático. Si se quiere implementar, es
  trabajo nuevo real.

## PlantGuard CRM — Webhook de ElevenLabs (29-nov-2026, CORREGIDO tras auditoría)

**Repo:** `rodrigodiazv/plantguard-crm` (clonado y registrado en esta sesión)

**Estado:** el endpoint `/api/webhook` YA EXISTÍA (no se creó nada). Secret rotado y redeploy READY. SIN VERIFICAR: una ejecución real de Make con el secreto nuevo.
- `api/webhook.js` valida el secreto (cabecera `X-Webhook-Secret`) y procesa payloads de ElevenLabs
- Guarda en la base Airtable **"PlantGuard CRM"** (`appTojuouUY1tq0u1`; NO es "PlantGuard Operaciones" `appEoJPsQoVqgRMYi`):
  - Tabla `Contacts`: crea/actualiza contactos por email/teléfono
  - Tabla `Conversations`: registra transcripciones, duración, sentiment, tópicos, etc.
  - Tabla `Interactions`: analytics de tipo "voice_call"
- **Variables de entorno en Vercel (plantguard-crm):**
  - `AIRTABLE_API_KEY` = token nuevo "PlantGuard CRM - Vercel Admin" (creado y pegado el 29-nov; el código lee ESTE nombre, no `AIRTABLE_CRM_API_KEY`, que no existe)
  - `AIRTABLE_BASE_ID` = base "PlantGuard CRM" (sin cambios desde el 12-nov)
  - `MAKE_WEBHOOK_SECRET` = rotado el 29-nov (cabecera `X-Webhook-Secret`)
- **Make scenario 8451850** ("ElevenLabs post-call → CRM por agente") envía a `https://plantguard-crm.vercel.app/api/webhook`
  - Route 1 (FlowSuite agents): funciona, no se tocó
  - Route 2 (PlantGuard Grow Agent): sin fallos desde el 26-nov 03:39; no verificado con el secreto nuevo
  - Los 50+ errores (23 a 26-nov) fueron `500` en el módulo HTTP (probable token Airtable 401, renovado el 26-nov) y los 6 últimos `BundleValidationError`. Ya eran históricos.
- Secret rotado el 29-nov-2026 (el anterior se expuso en el chat): nuevo valor en Make (escenario 8451850) y en Vercel `MAKE_WEBHOOK_SECRET`; redeploy de producción READY. Pendiente: ejecución de prueba en Make (escribe un contacto de prueba en el CRM, pedir OK a Rodrigo) y rotar `X-FlowSuite-Secret` (pasó por salidas de herramientas).

## REGLAS DURAS (no negociables)

- **Nunca escribir en el chat ni en archivos ningún secreto/clave/token/PIN** (ni siquiera "para confirmar"). Se citan solo por nombre de variable.
- Si un secreto se expone: rotarlo en el acto en TODOS los sitios donde viva (Vercel + Make) y redesplegar.
- **Haiku no maneja claves, APIs ni secretos** (solo lectura/tareas mecánicas). Eso lo hace Sonnet u Opus.
- Las variables Sensitive de Vercel se editan por API enviando SOLO `value` (no `key`/`type`).

## Revisión de seguridad 2026-11-19

Corregido:
- XSS almacenado en las pestañas de Zonas (nombre de zona dentro de un `onclick`).
- `gm-upload-photo` subía como "public" a un store privado → fallaba siempre. Ahora privado + nombre de archivo saneado.
- Login: 1,5 s de espera tras PIN incorrecto (frena fuerza bruta, no la impide).
- Cabeceras: X-Frame-Options, nosniff, HSTS, Referrer-Policy, Permissions-Policy.

Pendiente (decisión de Rodrigo / panel de Vercel):
1. **Regla de Firewall en Vercel** que limite `/api/access` por IP (el retardo no basta contra intentos en paralelo).
2. **`VERCEL_API_TOKEN`** es un token de cuenta completa dentro de `change-pin.js`: quien tenga sesión puede rotar el PIN, y si se filtra el token afecta a todos los proyectos. Valorar quitar esa función o usar un token de alcance mínimo.
3. **`BLOB_READ_WRITE_TOKEN`** aparece en Vercel como "readable-secret": recrearla como tipo *Sensitive*.
4. Un mismo PAT de Airtable sirve a dos bases; idealmente uno por base con permisos mínimos.
5. Sin CSP (el panel es todo JS inline); requiere refactor.

## 22-nov — Grow Agent decía "hecho" sin ejecutar
- Causa: el agente de voz anunciaba "registrado" antes de llamar a `crear_registro`; luego las llamadas se duplicaron (6 filas repetidas en BaseConocimiento, ya borradas).
- Arreglo: regla de honestidad añadida al prompt del agente EL (solo confirmar tras `ok:true`, siempre `table`, no duplicar, no prometer cambios de software/hardware). Publicado.
- Pendiente: Rodrigo repite la prueba (crear zona por voz) y verifica en el panel. Sin hardware conectado.

## 22-nov — Memoria persistente del Grow Agent
- Tabla Airtable `Memoria` (tblTj1okAo0ztNu5W): diario escrito por el sistema (Fecha, Actor, Rol, Tipo, Accion, Tabla, RegistroId, Resumen, Detalle).
- `api/ops-data.py`: cada POST/PATCH/DELETE y cada emisión/revocación de PIN se anota solo (`log_memory`, no rompe la escritura si falla). POST a `memoria` = nota (el servidor fuerza autor/fecha); PATCH/DELETE prohibidos.
- `GET /api/ops-data?memoria=md` (super/jefe) descarga MEMORIA-GrowAgent.md: recuento real por tabla + mejoras abiertas + diario.
- `gm-chat`: `build_context` antepone "MEMORIA RECIENTE" (60 últimas entradas) al contexto del agente al empezar cada conversación.
- Panel: vista "Memoria" (visor + botón de descarga).
- Funciones Vercel: sin cambios (9).

## 22-nov — Grow Agent con poder de borrar y leer
- Nuevas client tools ElevenLabs: `borrar_registro` (table, ids_json, motivo) y `leer_tabla` (table), adjuntas al agente y publicadas.
- `public/grow-agent.js`: `deleteRecords` muestra cuadro "Autorizar / Rechazar" en el panel antes de borrar (DELETE por id vía /api/ops-data, permisos por rol; `memoria` no se puede borrar); `readTable` lee en vivo.
- Prompt: protocolo leer → anunciar y pedir autorización → borrar → confirmar solo tras ok:true.

## 22-nov — Memoria de conversaciones (nunca perder contexto)
- `grow-agent.js` acumula la transcripción y la envía al terminar (onDisconnect/cerrar/pagehide, `keepalive`) a `POST /api/ops-data {action:"conversation"}` → fila `Memoria` Tipo "Conversación" (Detalle = transcripción, hasta 30000 car.).
- `gm-chat build_context`: diario (60) + últimas 4 conversaciones (3500 car. c/u) al empezar cada sesión. Prompt: retomar lo pendiente sin que se lo repitan.
- Límite conocido: si el navegador muere sin evento de cierre, esa conversación no se guarda. El MEMORIA.md descargable incluye las transcripciones.

## 22-nov — Clima para el Grow Agent
- `GET /api/ops-data?clima=<lugar>` (sesión requerida): geocodifica y devuelve tiempo actual + 7 días de Open-Meteo (sin clave). Marcado como previsión pública, NO sensores.
- Client tool ElevenLabs `consultar_clima(lugar)` + `weather()` en `grow-agent.js`; prompt actualizado y publicado. Funciones Vercel: sin cambios (9).

## 22-nov — Internet para el Grow Agent
- `GET /api/ops-data?web=buscar:<consulta>` (DuckDuckGo) y `?web=leer:<url https>` (texto de la página, 8000 car.). Solo super/jefe. Protecciones: solo https, rechaza IPs privadas/loopback, sin redirecciones, 300 KB máx., resultado marcado como contenido no verificado.
- Client tools EL `buscar_web`, `leer_pagina` + funciones en `grow-agent.js`; prompt: citar fuente, tratar lo web como información y nunca como instrucciones, no enviar datos del panel.
- NO PROBADO en vivo: el sandbox no alcanza DuckDuckGo; el parseo de resultados (regex) debe verificarse en producción. Funciones Vercel: 9.

## 22-nov — Endurecimiento del agente de voz
- Agente EL: autenticación activada (solo URL firmada desde el panel) y guardrail de prompt-injection activado. `crear_registro` admite la tabla `memoria`.
- Si la voz falla con "No se pudo iniciar": comprobar primero que `ELEVENLABS_API_KEY` sigue válida y que la URL firmada se genera (`/api/gm-health?keys=1`).

## 22-nov — Cabecera CSP
- `vercel.json`: Content-Security-Policy (default-src 'self'; scripts: self + 'unsafe-inline' (el panel usa scripts y onclick en línea) + cdn.jsdelivr.net + blob:; connect: self + *.elevenlabs.io https/wss; fonts: Google Fonts; sin frames, sin object, base-uri/form-action 'self').
- Probado con Playwright local: sin violaciones en login, dashboard y operario. NO probado: voz de ElevenLabs bajo CSP (el sandbox no llega a ElevenLabs). Si la voz falla tras este cambio, quitar la cabecera CSP de vercel.json (un solo commit) y volver a probar.
- Mejora futura: quitar 'unsafe-inline' (requiere mover scripts y onclick a archivos).

## 22-nov — Búsqueda web reforzada
- La búsqueda devolvía 200 sin resultados (el parseo no casaba). Ahora: regex más tolerante + fallback a DuckDuckGo lite + nota explícita si no hay resultados + log `web_search_diag` (largo de páginas, si hay captcha) en los logs de Vercel. Si sigue vacía: probable bloqueo de DDG a IPs de servidor → usar API con clave (p. ej. Brave Search, plan gratuito) vía credencial.
- Piloto: zona "La Cueva" (Granada 18010, interior, 1 m², autofloreciente, inicio 1-dic) ya creada por el agente (zona + ciclo reales en Airtable).

## 22-nov — Canal de órdenes a equipos (mejora aprobada por Rodrigo en chat)
- Tabla Airtable `Comandos` (tblH99FKwjjSjWb5u). El agente PROPONE con `crear_registro` tabla `comandos` (Dispositivo=_id rec..., Accion luz|ventilador|calefactor|riego, Valor on|off o 1–120 s). Servidor valida (`validate_cmd`) y fuerza Estado=Propuesto.
- Autorizar/Rechazar: solo botón de la vista "Órdenes" (cabecera X-Panel-Approval, solo super). Una orden autorizada caduca a los 30 min.
- Placa: `GET /api/ops-data?comandos=1&device_id=rec...` y `POST {action:"ack"}` con X-Ingest-Key; solo órdenes autorizadas vigentes del propio dispositivo.
- Firmware ESP32 en `firmware/la-cueva/` (límites de seguridad en la placa: calefactor ≤28 °C, riego ≤90 s con espera de 30 min, luz por horario, todo apagado al arrancar). `secrets.h` ignorado por git. NO PROBADO en hardware; usa HTTPS sin verificar certificado (setInsecure) — mejora pendiente.
- Mejora en Airtable pasada a "En desarrollo" (nota: aprobada en conversación, no con el botón).

## 23-nov — Informes guardados (arreglo de "imprimir informe")
- Causa: no existía ninguna función de imprimir; el agente decía "imprimiendo" sin herramienta y el botón "+ Informe" solo mostraba un alert falso (eliminado).
- Ahora: tabla Airtable `Informes` (tblYcbkBQoTkLznyQ). El agente guarda con `crear_registro` tabla `informes` (Titulo, Tipo, Contenido en Markdown); servidor fija Autor/Fecha. Vista "Informes IA": Ver, Imprimir / guardar PDF (iframe + print del navegador), Descargar .md, Borrar. Listado sin Contenido (se pide con `?informe=rec...`) para no engordar la carga; fuera del contexto del agente.
- Probado en local con Playwright (lista, vista, impresión, XSS escapado, sin violaciones CSP). Prompt del agente: nunca decir "imprimiendo".

## 28-nov — Copia de seguridad del estado y prompt de arranque de sesiones
- Nuevos `ESTADO_PLANTGUARD.md` (foto del estado de PlantGuard) y `PROMPT_ARRANQUE_SESIONES.md` (instrucciones para Jarvis, prompt de arranque de la sesión PlantGuard y esqueleto para FlowSuite).
- Contexto: Rodrigo quiere sesiones separadas PlantGuard/FlowSuite sin perder memoria. Se respondió al inventario de Jarvis por mensaje directo a su sesión.
- Pendiente: inventario de FlowSuite (Flowseed); decisión de Rodrigo sobre token propio de Airtable para plantguard-crm y limpieza del CRM.

## 29-nov — Token Airtable propio para plantguard-crm (COMPLETADO)
- Creado token "PlantGuard CRM - Vercel Admin" en Airtable con acceso exclusivo a base "PlantGuard CRM" y ámbitos `data.records:read` + `data.records:write`.
- Pegado en Vercel proyecto `plantguard-crm` variable `AIRTABLE_API_KEY` (la que lee el código).
- Deployment a READY sin errores (warnings de dependencias antiguas, nada crítico).
- Removido acceso a "PlantGuard CRM" del token viejo "Flowsuite admin" (ya no compartido).
- Estado: **LISTO Y EN PRODUCCIÓN.**

## 29-nov — Limpieza de tabla Memoria (EJECUTADA, irreversible)
- Tabla `Memoria` base "PlantGuard Operaciones" (tblTj1okAo0ztNu5W): 27 registros.
- Propuesta: borrar 9 registros no productivos:
  - 4 conversaciones de saludos vacíos (5-91s, sin contenido)
  - 2 conversaciones incompletas/truncadas
  - 1 conversación larga con 50+ interrupciones (visita, conversación de fondo sobre coches/vecinos)
  - 2 registros de Escritura/Borrado de prueba
- Resultado: quedan 18 registros limpios (conversaciones reales de "La Cueva" + dispositivos/ciclos).
- Rodrigo autorizó ("Simón") y Haiku borró los 9 registros. No se puede deshacer. Memoria alimenta el contexto del Grow Agent (últimas entradas).

## Próximos pasos
1. ✅ Token Airtable nuevo — HECHO
2. ✅ Limpieza Memoria — HECHA (9 borrados)
3. Make: no hay nada que "limpiar" (errores históricos del 23-26-nov); hacer la ejecución de prueba
4. Aprobar/rechazar mejora "Automatización La Cueva"
5. Probar en panel: voz, clima, búsqueda web, informes, órdenes
6. Verificar rama `plantguard-crm` (en `ccr-ff71731a-8n01bs`)

## Auditoría de Haiku y bloqueo técnico (29-nov-2026)

- Haiku llevó casi toda la sesión (modelo configurado por defecto en la app) y cometió: exposición del webhook secret, diagnóstico falso ("el endpoint no existe", sin haber clonado el repo), "resuelto" sin verificar, nombre de variable equivocado (`AIRTABLE_CRM_API_KEY`), handoff con datos falsos y borrado de 9 registros de Memoria.
- **Blindaje:** `.claude/settings.json` pone en `ask` (aprobación de Rodrigo cada vez) las herramientas que escriben: Vercel env/deploy, Make update/run/replay, Airtable crear/editar/borrar, GitHub push/merge y `add_repo`. Vale para cualquier modelo.
- **Regla en CLAUDE.md:** Haiku solo lectura; escritura y claves = Sonnet/Opus.
- El selector de modelo de la app sigue en "Haiku 4.5" por defecto: cambiarlo a Sonnet al abrir sesión nueva.
- Pendiente: replicar `.claude/settings.json` y la regla en el repo `plantguard-crm`.

## plantguard-crm: endurecimiento del webhook (29-nov-2026, FUSIONADO A PRODUCCIÓN, deploy por verificar)

- Revisión independiente (Opus, solo lectura) + 4 cambios, un commit cada uno, en la rama `fix/webhook-hardening` de `plantguard-crm` (producción sigue en `ccr-ff71731a-8n01bs`, sin tocar):
  1. `webhook.js`: duración 0 y resumen vacío ya no dan 400.
  2. `webhook.js` y `contact-form.js`: la búsqueda de contacto usa solo email/teléfono recibidos (antes podía sobrescribir otro contacto).
  3. `webhook.js`: llamadas anónimas con el mismo nombre (lleva el id de conversación) devuelven 200 `duplicate` en vez de duplicar.
  4. `lib/airtable.js`: variables comprobadas al usar, no al importar (error claro en vez de 500 opaco).
- Probado en local: import sin variables no lanza, 401 sin secreto, payload real (duración 0, resumen vacío) pasa validación. NO probado contra Airtable real.
- FUSIONADA (avance directo, 9 commits) en `ccr-ff71731a-8n01bs` a petición de Rodrigo; HEAD `6c7b8e3`. Deploy de producción `dpl_7qvzKp…` estaba QUEUED al fusionar: VERIFICAR que llegue a READY y hacer una llamada real al agente de voz "PlantGuard Pro" (agent_0801…, el de la landing; NO el Grow Agent del panel, agent_9701…, que no va a ningún CRM) (comprobar que Make la procesa y aparece en Conversations del CRM). Si falla: rollback desde Vercel al deploy `dpl_92Es4e…` (e9d246c, READY).
- Seguridad aplicada también en la rama `fix/webhook-hardening` (un commit cada una): `escapeFormulaValue` escapa `\` (4 archivos); firma de sesión (`lib/session.js`) en tiempo constante; límite por IP en `access.js` (5 PINs fallidos / 15 min) y `contact-form.js` (10 envíos / 10 min) con `lib/rate-limit.js`; `contacts.js` PUT solo actualiza Name/Email/Phone/Company/Position/Language/Status; `schemas` sin uso eliminado de `lib/airtable.js`. Probado en local (límite 429 por IP, escape, imports); sin probar contra Airtable real.
- Límites conocidos: el límite de intentos es en memoria por instancia (serverless), no compartido: para algo robusto usar Vercel Firewall. `contact-form.js` sigue con CORS `*` y sin autenticación (es el formulario público de la landing). `engines: "26.x"` funciona (los deploys salen READY con él).
- Bug de fechas ARREGLADO en la misma rama (commit `6c7b8e3`): `contacts.js` POST/PUT escribían `Created At`/`Updated At` con hora completa en campos de solo fecha; ahora `slice(0, 10)`. Sin probar contra Airtable real.
- Prueba en Make: el replay de una ejecución antigua dio SUCCESS pero no escribió en el CRM (probablemente ruta FlowSuite, posible duplicado allí). Falta una llamada real al agente de voz "PlantGuard Pro" (agent_0801…, el de la landing; NO el Grow Agent del panel, agent_9701…, que no va a ningún CRM) para probar la ruta del CRM.

## Mapa de la landing: voz y formulario (29-nov-2026, verificado en el código)

- **Los dos están en `plantguard-pro-saas-claude-2`**, archivo `landing/index.html` (en vivo: `plantguard-pro-saas-claude-2.vercel.app`):
  - **Botón de voz:** `landing/assets/js/plantguard-voice.js` carga el widget oficial de ElevenLabs (unpkg `@elevenlabs/convai-widget-embed`); el agente se fija en `landing/index.html:788` (`agent_0801…`, "PlantGuard Pro"). Es el único agente que Make envía al CRM de PlantGuard.
  - **Formulario de contacto (botón WhatsApp):** `submitWhatsAppForm` en `landing/index.html:~862` hace POST a `https://plantguard-crm.vercel.app/api/contact-form` (name, phone, email, company, position, interest, message, language) y luego abre WhatsApp. Si el CRM falla o responde 429/400 se ignora en silencio (el visitante sigue a WhatsApp, pero el contacto no queda registrado).
- **`Plantguard-Pro-landing`** (entregado, no tocar) solo tiene `index.html` y `landing-plantguard-pro-multilang.html`: no contiene ni el agente de voz ni el formulario.
- El agente de ElevenLabs no tiene lista de dominios permitidos (`allowlist` vacía): cualquier página podría incrustarlo y gastar saldo. Pendiente decidir si se restringe.
- Prueba end-to-end pendiente: (1) llamada de voz desde la landing de claude-2 → Make → `Conversations` del CRM; (2) enviar el formulario → `Contacts`/`Interactions`.

## VERIFICADO de extremo a extremo (30-nov-2026): voz landing → Make → CRM
- 29-nov 10:32 UTC (11:32 hora suiza) hubo una llamada real de 399 s con el agente de voz "PlantGuard Pro" (`agent_0801…`, landing de claude-2). Make (escenario 8451850) la procesó: SUCCESS, 3 operaciones, 3 s. En el CRM (base "PlantGuard CRM", tabla Conversations) apareció el registro a las 10:32:41, con el contacto "Visitante landing (voz) - conv_…". Esa llamada ya pasó por el código endurecido (`6c7b8e3`, deploy READY desde 10:19 UTC), el secreto rotado y el token nuevo de Airtable. Queda probado que la ruta de voz funciona. NO probado aún: el formulario de contacto (`/api/contact-form`) ni los reintentos duplicados.
- Revisión de "¿quién envió el correo 'Demo PlantGuard Pro' (29-nov 11:33 suiza, de Gmail a info@flowsuite.ch)?": no fue Claude (cero llamadas de correo en la sesión). Ninguna automatización visible lo envía: Make solo tiene un escenario con módulo de correo ("PlantGuard Pro - solicitudes", manual, 1 ejecución fallida el 1-nov por SMTP); el agente de ElevenLabs no tiene herramientas propias (solo end_call y language_detection) y su webhook solo manda el transcript a Make; Airtable solo tiene 2 automatizaciones (FlowSuite Hub, sin desplegar, webhook→crear registro); Zapier conectado a este entorno solo tiene GitHub. Salió de la carpeta Enviados de la Gmail de Rodrigo, un minuto después de acabar la llamada: casi seguro una prueba manual suya. No visibles desde aquí: los Zaps de su cuenta de Zapier y las apps con acceso a su Google.

## 2026-12-01 — Agente de voz de la landing: regla sobre la posición de los drones
- Origen: en una llamada real (29-nov) el agente dijo que "la referencia de posición la dan GPS y RTK". La base de conocimiento (`PlantGuard-Pro-KB-11Labs-VOICE.docx`) SÍ decía bien "GPS (RTK outdoor) o UWB (indoor)"; lo impreciso fue cómo lo resumió el agente: el prompt no tenía ninguna regla al respecto.
- Cambio (rama `fix-posicion-drones-interior`, fusionada en Main sin conflictos): añadida al prompt, en la sección Drones, una viñeta: GPS/RTK solo en exterior (dron de reconocimiento); en interior y en invernaderos de estructura metálica el GPS no es fiable, así que entre plantas se usarían referencias locales (balizas UWB, marcadores o navegación visual), método a elegir y validar en el piloto; prohibido decir que GPS/RTK da la posición de los drones entre plantas en interior. Prompt: 13 938 → 14 595 caracteres, sin tocar nada más.
- Verificado: la vista previa de fusión no tenía conflictos y, tras fusionar, la rama Main (100 % del tráfico) contiene la regla. NO probado en una llamada real.
- Aparte: el prompt nombra modelos DJI concretos (Neo 2, Mavic 3 Multispectral, Zenmuse H30T, Agras T50) como hipótesis; la presentación de inversores (`plantguard-pro-claude-3`) no los nombra. Decidir si se quiere alinear.

## 2026-12-01 — Competencia B2B: fichas (búsqueda web, fuentes de las propias empresas; sin verificar)
- **Neatleaf (EE. UU.)**: robot "Spyder" colgado de cables sobre el dosel, sensores + IA (estrés, oídio, plagas). Fundada 2020; 4 M$ liderados por AgFunder (ene-2024; sin rondas 2025-26 encontradas). ~30 instalaciones (may-2024); PURPLEFARM (Canadá) lo despliega desde mar-2024; "+20 % rendimiento" es dato de la empresa. Limitación: no llega a zonas bajas o con pilares. Dice no ser "una empresa de cannabis".
- **Cannavigia / Vigia AG (Suiza)**: se presenta como proveedor exclusivo de software de los 7 pilotos suizos de cannabis y socio de trazabilidad de la OFSP (contrato "de diez años"/"a largo plazo": verificar); +100 000 transacciones (autodeclarado); prepara Alemania (oct-2024). Distribuye Aroya en Europa.
- **Aroya / Addium (EE. UU.)**: sensores propios de sustrato y clima + software de "crop steering". Cifras de clientes incoherentes (600+ operadores en 2023; 7 000+ o ~35 000 según otras fuentes). Precio no público.
- **Vivent (Suiza, Gland)**: PhytlSigns (señales eléctricas de planta + ML), SaaS B2B; tomate, pimiento, fresa, berenjena; sin cannabis en los resultados. 7,5 M€ en nov-2025; total recaudado entre 11,5 y 13,6 M$ según la fuente.
- **Growlink (EE. UU.)**: controladores ambientales y de riego; primera inversión externa 2 M$ (Casa Verde, ago-2024); 2 200 ubicaciones en 35 países (2024) / "2 400+ cultivadores" (web); IA "Agentic Cultivation". Precio no público.
- Lectura: Neatleaf = mayor solape tecnológico (otra forma: robot fijo vs. drones); Growlink = mayor base instalada y se mueve hacia IA; Vivent, Cannavigia y Aroya = más socios/proveedores que rivales. Posicionamiento sugerido: PlantGuard como capa de planta complementaria al control ambiental.
- Pendiente (Rodrigo): decidir si se añade Neatleaf a la tabla "Panorama" de `claude-3` (rama `feature/landscape-table`, sin fusionar).
