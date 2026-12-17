# Reporte de estado para revisión — Smile Haven Dental

Fecha de corte: 2026-12-17. Workspace: `C:\Users\brian\Desktop\PPP IV`.
Convención de origen: **[ejecutado]** = comprobado ejecutando un comando/consulta en este workspace; **[código]** = leído en archivos; **[supuesto]** = deducido, sin comprobación directa.
Rutas relativas: `B/` = `smile-haven-backend/`, `F/` = `smile-haven-frontend/`. No se incluyen secretos: solo se indican ruta y tipo cuando aparecen.

---

## 1. Resumen (máximo 10 líneas)

1. [código] Implementado en código: login/registro, JWT con refresco rotativo, agenda, disponibilidad, ciclo de vida de citas, alta rápida de pacientes, catálogo, notificaciones y reportes.
2. [ejecutado] **Pero la DB de desarrollo está desincronizada**: faltan 13 columnas de las dos últimas migraciones, así que varias consultas de la API referencian columnas inexistentes y fallarían en runtime.
3. [ejecutado] Solo están aplicadas `20261211T1226_init` y `20261215T0212_agenda_citas_bloques`; pendientes `20261216T0436…` y `20261216T1200…`.
4. [ejecutado] Compilan y pasan pruebas: `tsc --noEmit` (backend), `npm run build` (frontend), `npm test` (32/32 unitarios sin DB).
5. [código] No hay endpoints de paciente autenticado (`GET /citas/mias`, `GET/PATCH /pacientes/yo`): el panel del paciente es informativo.
6. [código] Worker sin proveedor real (notificaciones fallan), `scheduler.ts` vacío y sin proyector de eventos `cita.*` a `Notificacion`.
7. [código] Sin módulo de Cobros; README con datos obsoletos (cuentas de prueba en frontend, contraseñas sembradas, módulos inexistentes).
8. [ejecutado] Registrar con un celular ya creado por recepción crea un segundo paciente duplicado (no hay `UNIQUE` en celular).
9. [ejecutado] Mojibake en textos visibles y documentación que describe otra rama de Neon como `production`.
10. [supuesto] Sin repositorio Git, no hay historial ni diff auditable; la persona revisora debe basarse en este archivo y en el código actual.

---

## 2. Estado por módulo

| Módulo | Estado | Base (rutas y líneas) |
|---|---|---|
| Auth | **Implementado** (con observaciones) | [código] `B/src/modules/auth/http/routes.ts:61-152` (7 endpoints), `B/src/modules/auth/application/auth-service.ts:92-166`, `B/src/modules/auth/infra/{jwt,password,refresh-token,rate-limiter}.ts`. [código] Sin endpoint de perfil editable; `GET /auth/yo` sí existe (`routes.ts:137-142`). |
| Pacientes | **Parcial** | [código] `B/src/modules/pacientes/http/routes.ts:22-40` (GET + POST), `B/src/modules/pacientes/infra/paciente-repo.ts:52-79` (búsqueda con `ILIKE` y escape). [código] Sin alta/edición independiente en frontend; el alta vive dentro del modal de nueva cita (`F/src/components/agenda/NuevaCitaModal.tsx:173`). [ejecutado] Sin `UNIQUE` en celular. |
| Catálogo | **Implementado** | [código] `B/src/modules/catalogo/http/routes.ts:38-73`: GET tratamientos/profesionales + POST/PATCH tratamientos solo admin. [código] `B/src/modules/catalogo/README.md:3` dice "lectura", desactualizado. |
| Disponibilidad | **Implementado** | [código] `B/src/modules/disponibilidad/http/routes.ts:14-21`, aplicación en `B/src/modules/disponibilidad/application/disponibilidad-service.ts`. |
| Citas | **Implementado** (parcial para pacientes) | [código] `B/src/modules/citas/http/routes.ts:62-137` (8 endpoints). [código] Falta `GET /citas/mias` que el README promete (`B/src/modules/citas/README.md:8`). |
| Agenda | **Implementado** | [código] `B/src/modules/agenda/http/routes.ts:12-19`; aplicación/infra en `B/src/modules/agenda/{application,infra}/`. [código] Solo lectura; las mutaciones están en módulo citas. |
| Notificaciones | **Parcial** | [código] `B/src/modules/notificaciones/http/routes.ts:16-23` (solo GET), `B/src/modules/notificaciones/application/worker.ts` con `EnviadorWhatsAppNoConfigurado` (`B/src/entrypoints/worker.ts:7`). [código] Sin envío real; reintentos y consulta sí implementados. |
| Reportes | **Implementado** (MVP) | [código] `B/src/modules/reportes/http/routes.ts:12-19`, `B/src/modules/reportes/application/reportes-service.ts:23-89`. |
| Frontend | **Implementado** (con deuda documental) | [código] `F/src/App.tsx:71-145` (10 rutas), pantallas en `F/src/pages/`. [código] README desactualizado: `F/README.md:49` anuncia "Cuentas de prueba" y `:53-56` contraseñas sembradas; el componente `DevAccounts.tsx` ya no existe. |

**[ejecutado + código]** Advertencia transversal: "implementado" no equivale a "funciona contra la DB actual". El código de pacientes, catálogo, notificaciones y citas consulta/escribe 13 columnas que la DB no tiene (ver §4 y §10), por lo que esos endpoints fallarían en runtime hasta aplicar las migraciones pendientes. No se ejecutaron esas rutas contra la API en vivo para confirmarlo.

---

## 3. Endpoints

Todos responden el sobre `{ codigo, mensaje, traceId, detalles? }` (`B/src/shared/http/error-handler.ts:6-23`). Los errores `ZodError` se traducen a **422 `VALIDACION_FALLIDA`** con `detalles[{ campo, codigo?, mensaje }]` (`error-handler.ts:56-70`). Los códigos estables están en `B/src/shared/errors/app-error.ts:14-69`. Las filas siguientes son **[código]** (rutas y esquemas leídos); la traducción de errores también **[código]**.

| Método | Ruta | Roles | Validaciones principales | Códigos de error / éxito |
|---|---|---|---|---|
| GET | `/health/live`, `/health/ready` | Público | — | [código] 200; `ready` → 503 `SERVICIO_NO_DISPONIBLE` si DB caída (`B/src/shared/http/server.ts:21-33`) |
| POST | `/auth/registro` | Público | `nombre`, `apellido`, `celular`, `correo`, `contrasena` con esquemas compartidos (`B/src/modules/auth/http/routes.ts:23-29`); límite 20/min (`:61-70`) | [código] 201; 422 `VALIDACION_FALLIDA`; 409 `CORREO_YA_REGISTRADO`; 429 `DEMASIADOS_INTENTOS` |
| POST | `/auth/sesiones` | Público | `correo` email, `contrasena` no vacía (`routes.ts:31-34`); límite 60/min (`:83-92`) | [código] 200; 401 `CREDENCIALES_INVALIDAS`; 429 `DEMASIADOS_INTENTOS` |
| POST | `/auth/refresco` | Público + `X-Requested-With` | Cabecera obligatoria (`routes.ts:105-109`); cookie `shd_refresh` | [código] 400 `CABECERA_REQUERIDA`; 401 `NO_AUTENTICADO`/`TOKEN_VENCIDO`/`SESION_REVOCADA` |
| POST | `/auth/cierre` | Público | Lee cookie; **no** exige `X-Requested-With` (`routes.ts:130-135`) | [código] 200 `{ok:true}` |
| GET | `/auth/yo` | Autenticado (cualquier rol) | Bearer JWT (`routes.ts:137-142`) | [código] 401 |
| POST | `/auth/personal` | Admin | correo, contraseña, rol ∈ personal (`routes.ts:36-40`, `:144-152`) | [código] 201; 409 `CORREO_YA_REGISTRADO` |
| GET | `/pacientes` | recepcion, profesional, admin | `buscar` ≤ 80 chars (`B/src/modules/pacientes/http/routes.ts:11-13`, `:22-29`) | [código] 200; 422 |
| POST | `/pacientes` | recepcion, admin | `nombre` 2-60 letras, `apellido` 2-60 letras, celular E.164 (`routes.ts:15-19`, `:31-39`) | [código] 201; 422 |
| GET | `/agenda` | recepcion, profesional, admin | `dia` `YYYY-MM-DD` opcional, `profesionalId` opcional (`B/src/modules/agenda/http/routes.ts:6-19`) | [código] 200; 422 |
| GET | `/disponibilidad` | recepcion, profesional, admin | `dia` `YYYY-MM-DD`, `tratamientoId`, `profesionalId`/`excluirCitaId` opcionales (`B/src/modules/disponibilidad/http/routes.ts:6-21`) | [código] 200; 422 |
| POST | `/citas` | recepcion, admin | `Idempotency-Key` 8-200; `pacienteId`/`tratamientoId`/`horarioId` 1-64; `duracionMin` opcional 15-240 múltiplo 15 (`B/src/modules/citas/http/routes.ts:20-39`, `:49-71`) | [código] 200/201; 400 `IDEMPOTENCY_KEY_REQUERIDA`; 409 `HORARIO_NO_DISPONIBLE`, `IDEMPOTENCY_KEY_CONFLICT`; 422 |
| GET | `/citas/:id` | recepcion, profesional, admin | `id` 1-64 (`citas/http/routes.ts:73-80`) | [código] 404 `CITA_NO_ENCONTRADA`; 422 |
| POST | `/citas/:id/confirmacion` | recepcion, admin | `duracionMin` opcional (`routes.ts:41-43`, `:82-90`) | [código] 409 `AJUSTE_EN_CONFLICTO`, `CONFLICTO_ESTADO`; 422 |
| POST | `/citas/:id/reprogramacion` | recepcion, profesional, admin | `horarioId` obligatorio (`routes.ts:45-47`, `:92-100`) | [código] 409 `ANTICIPACION_INSUFICIENTE`, `AJUSTE_EN_CONFLICTO`, `CONFLICTO_ESTADO` |
| POST | `/citas/:id/cancelacion` | recepcion, profesional, admin | `id` 1-64 (`routes.ts:102-109`) | [código] 409 `ANTICIPACION_INSUFICIENTE`, `CONFLICTO_ESTADO` |
| POST | `/citas/:id/cancelacion/deshacer` | recepcion, admin | `id` 1-64 (`routes.ts:111-118`) | [código] 409 `AJUSTE_EN_CONFLICTO`, `CONFLICTO_ESTADO` |
| POST | `/citas/:id/atencion`, `/citas/:id/finalizacion` | recepcion, profesional, admin | `id` 1-64 (`routes.ts:120-136`) | [código] 409 `CONFLICTO_ESTADO` |
| GET | `/tratamientos` | Autenticado; inactivos solo admin | `incluirInactivos` `'true'/'false'` (`B/src/modules/catalogo/http/routes.ts:15-20`, `:38-42`) | [código] 200; 422 |
| POST | `/tratamientos` | Admin | `nombre` 2-120, `duracionMin` entero + rango 15-240 múltiplo 15 (`catalogo/http/routes.ts:22-25`, `:44-52`) | [código] 201; 422 `DURACION_INVALIDA`/`VALIDACION_FALLIDA`; 409 `TRATAMIENTO_NOMBRE_DUPLICADO` |
| PATCH | `/tratamientos/:id` | Admin | Al menos un campo entre `nombre`, `duracionMin`, `activo` (`routes.ts:27-35`, `:54-68`) | [código] 200; 422; 409 `TRATAMIENTO_NOMBRE_DUPLICADO` |
| GET | `/profesionales` | Autenticado | `tratamientoId` opcional 1-64 (`catalogo/http/routes.ts:11-13`, `:70-73`) | [código] 200; 422 |
| GET | `/notificaciones` | recepcion, admin | `estado` enum, `citaId`, `desde`/`hasta` `YYYY-MM-DD`, `cursor`, `limite` 1-100 (`B/src/modules/notificaciones/http/routes.ts:6-23`) | [código] 200 paginado; 422 |
| GET | `/reportes/resumen` | recepcion, admin | `desde`/`hasta` opcionales `YYYY-MM-DD` (`B/src/modules/reportes/http/routes.ts:6-19`) | [código] 400 `FECHA_INVALIDA`; 422 `RANGO_INVALIDO` (máx. 90 días, `B/src/modules/reportes/application/reportes-service.ts:29-36`) |

[código] No hay endpoint `GET /citas/mias` ni `GET/PATCH /pacientes/yo`, aunque el README de citas los menciona (`B/src/modules/citas/README.md:8`). [código] Tampoco hay endpoints de escritura para notificaciones ni para Cobros.

---

## 4. Datos

### Modelos y campos actuales del contrato

**[código]** `B/src/prisma/contract.prisma`: 10 modelos y 3 enums.
- `Paciente` (`:32-47`): `id`, `nombre`, `apellido` (default `""`), `nombreCompleto` (default `""`), `nombreBusqueda` (default `""`), `celular`, `creadoEn`; relaciones `cuenta`, `citas`.
- `Cuenta` (`:49-59`): `id`, `pacienteId?` único, `correo` único, `contrasenaHash`, `rol`, `ultimoAcceso?`, `creadoEn`.
- `TokenRefresco` (`:61-75`): `id`, `cuentaId`, `familiaId`, `hash` único, `creadoEn`, `expiraEn`, `familiaExpiraEn`, `usadoEn?`, `revocadoEn?`.
- `Tratamiento` (`:77-98`): `id`, `nombre`, `duracionMin`, `activo` default `true`, `actualizadoEn`, `actualizadoPorCuentaId?`.
- `Profesional` (`:100-108`), `ProfesionalTratamiento` (`:110-117`, PK compuesta), `Dia` (`:119-124`, `fecha` único, `esReservable`), `Horario` (`:126-138`, dos únicos).
- `Cita` (`:140-177`): `id`, `codigo` único, `pacienteId`, `tratamientoId`, `horarioId`, `profesionalId`, `inicioEn`, `duracionMin` default 45, `estado`, `estadoPrevio?`, `canceladaEn?`, `canceladaPorCuentaId?`, `confirmadaEn?`, `atencionIniciadaEn?`, `atencionFinalizadaEn?`, `recordatorioEnviadoEn?`, `creadoEn`, `actualizadoEn`.
- `CitaBloque` (`:179-190`), `Notificacion` (`:192-210`), `OutboxEvento` mapeado a `outbox_evento` (`:212-224`), `ClaveIdempotencia` (`:226-233`).
- Enums: `Rol` (`:8-14`), `EstadoCita` (`:16-23`), `EstadoNotificacion` (`:25-30`).

### Migraciones: aplicadas y pendientes

**[ejecutado]** Consultas de solo lectura a `information_schema`/`pg_constraint`/`pg_indexes` (2026-12-17) contra la DB configurada en `.env`:

| Migración (`B/migrations/app/…`) | Estado | Evidencia |
|---|---|---|
| `20261211T1226_init` | **Aplicada** | [ejecutado] Tablas base, checks de estado/código/duración de `Cita`, únicos de `Cuenta`, `Notificacion`, `outbox_evento` presentes. |
| `20261215T0212_agenda_citas_bloques` | **Aplicada** | [ejecutado] Tabla `CitaBloque`, columnas de atención, check `cita_duracion_valida_b329d458` e índice parcial de bloques presentes. |
| `20261216T0436_config_tratamientos_notificaciones_reportes` | **Pendiente** | [ejecutado] En `Tratamiento` solo existe el check `tratamiento_duracion_positiva_306814ff`; no hay columnas `activo`/`actualizadoEn`/`actualizadoPorCuentaId` ni check `tratamiento_duracion_valida`. En `Notificacion` faltan `creadoEn`/`intentos`/`ultimoError`/`proximoIntentoEn`. |
| `20261216T1200_paciente_nombre_apellido_busqueda` | **Pendiente** | [ejecutado] `Paciente` tiene solo `id`, `nombre`, `celular`, `creadoEn`; check `paciente_nombre_min_len_f20d937b` exige ≥3; no hay `apellido`, `nombreCompleto`, `nombreBusqueda` ni su índice. |

**[ejecutado]** Conteos previos a la migración: 4 pacientes, 7 tratamientos, 6 citas; 0 filas violarían `tratamiento_duracion_valida`, 0 violarían `paciente_nombre >= 2`, 0 tendrían celular fuera de E.164. **[código]** Ninguna migración se aplicó en esta pasada.

### Restricciones e índices REALES en la DB de desarrollo

**[ejecutado]** `pg_constraint` (`contype`: `c` CHECK, `u` UNIQUE, `p` PK, `f` FK, `n` NOT NULL) y `pg_indexes`:

- **CHECK**: `Cita_estado_check_919da091`, `Cita_estadoPrevio_check_78de898b` (ambos con los 5 estados), `cita_codigo_formato_bd956f2e` (`^SHD-[A-Z0-9]{4}$`), `cita_duracion_valida_b329d458` (15-240, múltiplo 15), `Cuenta_rol_check_68e5350e`, `Notificacion_estado_check_a88ac7f9`, `paciente_celular_bo_83d15a5c` (`^\+591[67][0-9]{7}$`), `paciente_nombre_min_len_f20d937b` (≥3), `tratamiento_duracion_positiva_306814ff` (>0).
- **Únicos parciales**: `cita_horario_activo_unique_75b6c100` → `UNIQUE (horarioId) WHERE estado <> 'cancelada'`; `cita_bloque_activo_unique_4d644d78` → `UNIQUE (profesionalId, inicio) WHERE activo`. **[ejecutado] No existe ninguna restricción de exclusión** (`contype = 'x'`), ni en la DB ni en el contrato.
- **Únicos completos**: PK de todas las tablas; `Cita_codigo_key`, `Cita_id_profesionalId_key`, `Cuenta_correo_key`, `Cuenta_pacienteId_key`, `Dia_fecha_key`, `Horario_diaId_profesionalId_horaInicio_key`, `Horario_id_profesionalId_horaInicio_key`, `Notificacion_eventoId_key`, `TokenRefresco_hash_key`, PK compuesta de `ProfesionalTratamiento` y `CitaBloque`.
- **FK relevantes**: `Cita(pacienteId, tratamientoId, profesionalId, horarioId)` → las tres primeras tablas y `Horario(id, profesionalId, horaInicio)`; `CitaBloque(citaId, profesionalId)` → `Cita(id, profesionalId)`; `Cuenta(pacienteId)` → `Paciente`; `Notificacion(citaId)` → `Cita`; `TokenRefresco(cuentaId)` → `Cuenta`.
- **Índices de apoyo** con nombre con hash: `Cita_horarioId_idx_c9e4c1b4`, `Cita_inicioEn_idx_703d5667`, `Cita_pacienteId_idx_8734dc3f`, `Cita_profesionalId_idx_33fada25`, `Cita_profesionalId_inicioEn_idx_663bf311`, `Cita_tratamientoId_idx_4dc4b0f4`, `Notificacion_citaId_idx_27713352`, `TokenRefresco_*`, `outbox_pendientes_idx_898dcfa0`.

### Diferencias con `src/prisma/contract.prisma`

**[ejecutado]** Comparación contrato vs. DB:

1. `Paciente`: el contrato tiene `apellido`, `nombreCompleto`, `nombreBusqueda`, check `paciente_nombre >= 2`, check `paciente_apellido_len <= 60` e índice `paciente_nombre_busqueda_idx`; la DB no los tiene y conserva el check ≥3.
2. `Tratamiento`: el contrato tiene `activo`, `actualizadoEn`, `actualizadoPorCuentaId`, check `tratamiento_duracion_valida` y único parcial `tratamiento_nombre_activo_unique`; la DB no los tiene.
3. `Notificacion`: el contrato tiene `creadoEn`, `intentos`, `ultimoError`, `proximoIntentoEn` e índices `(citaId,creadoEn)` y `(estado,creadoEn)`; la DB solo tiene el índice `Notificacion_citaId_idx_27713352`.
4. `Cita`: faltan en DB `canceladaPorCuentaId`, `atencionIniciadaEn` y `atencionFinalizadaEn`; la DB additionally tiene `recordatorioEnviadoEn` (también en el contrato, `:155`).
5. Nombres de constraints/índices con hash difieren de los nombres lógicos del contrato en todos los casos (p. ej. `paciente_nombre_min_len` vs `paciente_nombre_min_len_f20d937b`; `cita_bloque_activo_unique` vs `cita_bloque_activo_unique_4d644d78`). **[supuesto]** Prisma deriva el sufijo al emitir; la semántica coincide donde ambos existen.
6. **[código]** La migración manual `20261216T1200…` intenta borrar `paciente_nombre_min_len_b329d458`, que **[ejecutado]** no existe; conviene regenerarla con `prisma migration plan` y conservar solo el backfill manual.
7. **[ejecutado]** `prisma.ledger` tiene 4 filas: una operación legacy (que creó `public.User`, hoy inexistente), el `_prisma` baseline, `8e07c32c…` (destino del `init`) y `20261215T0212_agenda_citas_bloques` con hash coincidente con su `migration.json`. No hay filas para las dos migraciones pendientes.
8. **[ejecutado]** El único `UNIQUE` parcial sobre tratamientos (`tratamiento_nombre_activo_unique_d588ec2c`) está ausente; en consecuencia **[código]** la detección de duplicados por nombre en `B/src/modules/catalogo/application/catalogo-service.ts:31-33` no puede funcionar hoy.
9. **[ejecutado]** Índices presentes en la DB pero no declarados en el contrato (soporte a FK): `Cita_horarioId_profesionalId_inicioEn_idx_f20df000`, `Cita_tratamientoId_idx_4dc4b0f4`, `Horario_diaId_idx_6a12069c`, `CitaBloque_citaId_profesionalId_idx_59ad6692`, `CitaBloque_profesionalId_idx_33fada25`, `ProfesionalTratamiento_profesionalId_idx_33fada25`, `ProfesionalTratamiento_tratamientoId_idx_4dc4b0f4`.
10. **[ejecutado]** Existen tablas internas `prisma.config`, `prisma.contract`, `prisma.ledger`, `prisma.signatures`; no hay `_prisma_migrations`. Extensiones instaladas: solo `plpgsql`; `pg_trgm` y `unaccent` están disponibles pero no instaladas (coherente con el comentario de la migración 1200).
11. **[ejecutado]** La migración `20261216T1200…` no tiene `migration.json` ni `ops.json`, por lo que Prisma no puede encadenarla ni registrarla en el ledger tal como está. **[supuesto]** `npm run db:verify` fallaría por la desincronización (no se ejecutó para no alterar la DB).

---

## 5. Reglas de negocio implementadas y dónde

Todo lo de esta sección es **[código]** (lectura de `B/src/modules/*`), salvo que se indique lo contrario.

- **Duración y márgenes** — `B/src/modules/citas/domain/tiempos.ts:10-16`: atención estándar 45 min, llegada 15 min, salida 15 min, margen total 30 min, paso 15 min, rango 15-240 min. `validarDuracionMin` en `:18-25`; `minutosDeOcupacion` = duración + 30 en `:27-29`; `bloquesDeOcupacion` genera bloques de 15 min en `:37-44`; `cabeEnJornada` exige terminar el mismo día local de Bolivia, ≤12:00 en mañana y ≤18:00 en tarde, y rechaza 12:00-14:00 (`:56-67`). En HTTP, `esquemaDuracion` en `B/src/modules/citas/http/routes.ts:24-32`. La creación usa `entrada.duracionMin ?? tratamiento.duracionMin` (`B/src/modules/citas/application/citas-service.ts:205`), por lo que en la práctica el default es la duración del tratamiento, no el `45` del contrato (`B/src/prisma/contract.prisma:148`). Presentación al cliente en `B/src/modules/citas/domain/presentacion.ts:81-102` (`llegada`, `inicioEstimado` +15, `finAtencion` +15+duración, `salida` +30+duración).
- **Estados y transiciones** — enum en `B/src/prisma/contract.prisma:16-23` (`por_confirmar`, `confirmada`, `atendiendo`, `completada`, `cancelada`). Implementación en `B/src/modules/citas/application/citas-service.ts`: crear → `por_confirmar` (`:40-57` de `infra/citas-repo.ts`); confirmar desde `por_confirmar`/`confirmada` (`:298-372`); reprogramar conserva el estado (`:374-456`); cancelar desde cualquier estado salvo `completada` (`:458-489`); deshacer → `estadoPrevio` (`:491-546`); iniciar atención (`:548-566`); finalizar (`:568-586`). `completada` es terminal. [código] `estadoPrevio` se limpia al deshacer, pero **`canceladaPorCuentaId` no se limpia** (`:471-476` vs `:521-525`).
- **Regla de 12 h** — `ANTICIPACION_MIN_MS` en `B/src/modules/citas/application/citas-service.ts:43`, `exigirAnticipacion` en `:45-50`: **admin exento**; error `ANTICIPACION_INSUFICIENTE` 409 (`B/src/shared/errors/app-error.ts:35-40`). Se aplica solo a **reprogramar** (`:390`) y **cancelar** (`:467`), contra `cita.inicioEn` (hora de llegada). [código] No se aplica al crear, confirmar, deshacer ni iniciar/finalizar: se puede crear una cita con menos de 12 h y luego no poder cancelarla sin admin.
- **Cancelación y deshacer** — `cancelarCita` bloquea la fila (`forUpdate()` `:462`), guarda `estadoPrevio`, `canceladaEn` y `canceladaPorCuentaId` (`:471-476`), desactiva bloques (`B/src/modules/citas/infra/citas-repo.ts:98-100`) y escribe evento `cita.cancelada` en la misma transacción (`:477-482`). `deshacerCancelacion` reactiva/reinserta bloques (`:509-519`), restaura estado y limpia `canceladaEn` (`:521-525`), emite `cita.cancelacion_deshecha` (`:527-530`). [código] Si la cita ya está cancelada y faltan <12 h, una segunda cancelación devuelve `ANTICIPACION_INSUFICIENTE` porque la comprobación va antes del idempotente (`:467` vs `:469`).
- **Doble reserva** — índice único parcial `cita_bloque_activo_unique` sobre `(profesionalId, inicio) WHERE activo` (`B/src/prisma/contract.prisma:188`, migración `20261215T0212.../migration.ts:119-125`) e índice `cita_horario_activo_unique` sobre `horarioId WHERE estado <> 'cancelada'` (`contract.prisma:171`, `20261211T1226_init/migration.ts:335-341`). `esViolacionUnica` detecta SQLSTATE 23505 (`B/src/shared/db/transaction.ts:56-80`). En crear, la violación se traduce a `HORARIO_NO_DISPONIBLE` 409 (`citas-service.ts:272-280`); en confirmar/reprogramar/deshacer, a `AJUSTE_EN_CONFLICTO` 409 (`:361-369`, `:445-453`, `:536-543`). `FOR UPDATE` en todas las mutaciones (`:308`, `:383`, `:462`, `:496`, `:550`, `:570`). La creación exige `Idempotency-Key` de 8-200 chars (`citas/http/routes.ts:49-59`); hash SHA-256 y reutilización de respuesta en `citas-service.ts:62-78`, `:154-167`, `:282-292`. [código] `describirConflicto` (`:93-137`) calcula la duración máxima libre restando márgenes.
- **Notificaciones** — 5 intentos totales con backoff 1/5/15/60 min (`B/src/modules/notificaciones/domain/tipos.ts:4-6`, `:35-39`); errores permanentes → `fallida` sin reintentos (`:8-19`); mensajes sanitizados (`:21-33`). Reclamo con `FOR UPDATE SKIP LOCKED` y lease de 2 min en `B/src/modules/notificaciones/infra/notificaciones-repo.ts:123-145`; lote de 20 y bloqueo asesor en `B/src/modules/notificaciones/application/worker.ts:26-75`. [código] `B/src/entrypoints/worker.ts:7` usa `EnviadorWhatsAppNoConfigurado`, que falla permanente: **hoy toda notificación pendiente pasa a `fallida` en el primer intento**. [código] No existe proyector que convierta eventos `cita.*` del outbox en filas de `Notificacion`: `procesarLoteOutbox`/`crearNotificacion` solo están definidos, nunca llamados bajo `src/`. [código] `Dia.esReservable` (`contract.prisma:122`) se lee en agenda (`B/src/modules/agenda/application/agenda-service.ts:58-63`) pero no se valida al crear ni al consultar disponibilidad. [código] `excluirCitaId` de `GET /disponibilidad` se usa sin verificar titularidad (`B/src/modules/disponibilidad/application/disponibilidad-service.ts:84`).

---

## 6. Seguridad

- **JWT de acceso** — **[código]** HS256 en firma y verificación (`B/src/modules/auth/infra/jwt.ts:22`, `:41`), `kid` desde `JWT_KEY_ID` (default `v1`, `B/src/config/env.ts:13`) pero **no se valida al verificar** (`jwt.ts:40-45`). Claims: `sub`=cuentaId, `rol`, `iss`, `aud`, `iat`, `exp`, `jti` uuidv7 (`jwt.ts:17`, `:21-28`), todos exigidos en `requiredClaims` (`:44`). TTL `JWT_ACCESS_TTL_SECONDS` default 900 s = 15 min (`env.ts:12`). Expirado → `TOKEN_VENCIDO` 401; resto → `SESION_REVOCADA` 401 (`jwt.ts:62-67`). Coincide con la ADR (`B/docs/adr/0002-jwt-con-refresco-rotativo.md:7-12`) salvo que `kid` no se comprueba. **[código]** El guard `autenticar` lee `Authorization: Bearer …` (`B/src/modules/auth/http/guards.ts:13-28`); `requerirRoles` delega en `verificarRol` y produce 401/403 (`guards.ts:30-34`, `B/src/modules/auth/application/auth-service.ts:64-74`).
- **Refresco y rotación** — **[código]** Token opaco de 32 bytes aleatorios en base64url (`B/src/modules/auth/infra/refresh-token.ts:7-12`), guardado solo como SHA-256 hexadecimal (`:15-16`), con constraint `TokenRefresco_hash_key`. TTL deslizante 14 días limitado por techo absoluto de 30 días (`env.ts:14-15`; `auth-service.ts:87-90`, `:228-230`, `:322`). Rotación con `forUpdate()` y nueva fila en la misma familia (`auth-repo.ts:77-82`; `auth-service.ts:324-333`). Reutilización, expiración o cuenta inexistente → revoca toda la familia (`auth-service.ts:292-320`), lanzando el error **después del commit** (`:348-350`). Cierre revoca la familia (`auth-service.ts:384-400`).
- **Cookie y CSRF** — **[código]** Cookie `shd_refresh` (`B/src/modules/auth/domain/tipos.ts:7`) con `httpOnly: true`, `secure` según `COOKIE_SECURE` (default `true`), `sameSite: 'strict'`, `path: '/auth'`, `expires` (`B/src/modules/auth/http/routes.ts:42-50`, `env.ts:16`). `X-Requested-With` solo se exige en `/auth/refresco` (`routes.ts:105-109`); **no** en `/auth/cierre` (`:130-135`). CORS con origen único, `credentials: true` y cabeceras permitidas (`B/src/shared/http/plugins.ts:13-18`); Helmet con CSP desactivado (`:9-11`); `trustProxy: true` (`B/src/shared/http/server.ts:14`).
- **Límites de intentos** — **[código]** `@fastify/rate-limit` global `false` (`plugins.ts:22-24`); 20/min en registro y 60/min en login (`auth/http/routes.ts:61-70`, `:83-92`). Limitador interno de fallos: 15 min, 5 fallos por `correo|ip` y 25 por IP, **`Map` en memoria por proceso** (`B/src/modules/auth/infra/rate-limiter.ts:8-13`, `:36-41`); tras login exitoso no se limpia el contador por IP (`:51-53`). Exceder → 429 `DEMASIADOS_INTENTOS`.
- **Hash de contraseñas** — **[código]** Argon2id con `memoryCost: 65536`, `timeCost: 3`, `parallelism: 1` (`B/src/modules/auth/infra/password.ts:1`, `:7-12`, `:18-23`); verificación dummy cuando el correo no existe (`password.ts:37-40`; `auth-service.ts:212-219`). Requisito en registro: solo ≥8 caracteres (`B/src/modules/pacientes/domain/validaciones.ts:124-134`).
- **Protección por rol** — **[código]** Detalle completo en la sección 3. Resumen: públicos salud y los cuatro endpoints `/auth`; `/auth/yo` y `/tratamientos`/`/profesionales` requieren solo Bearer válido; `/auth/personal`, POST/PATCH `/tratamientos` → admin; `/pacientes` GET → recepción/profesional/admin, POST → recepción/admin; `/agenda` y `/disponibilidad` → recepción/profesional/admin; `/citas/*` → `GESTION` (crear, confirmar, deshacer) o `AGENDA` (detalle, reprogramar, cancelar, atender, finalizar); `/notificaciones` y `/reportes/resumen` → recepción/admin. El rol `paciente` **no** puede llamar a ningún endpoint operativo. **[código]** `paciente` no tiene ni siquiera `GET /citas/mias`, que la ADR/README prometen.
- **Cuentas de prueba / seeds** — **[código]** `B/db/seeds/seed.ts` exige `NODE_ENV=development` (`:185-187`) y las dos variables de contraseña (`:45-64`), crea cuentas de **recepción** y **admin** (`:55-66`, `:164-181`), 7 tratamientos, 3 profesionales, 21 días de horarios; es idempotente. Imprime la contraseña usada por stdout (`:202-205`). **[código]** `B/ops/tmp-smoke.ts:75-84` contiene una credencial literal fija de prueba y `:97-105` crea un paciente de prueba con celular fijo. **[ejecutado]** No hay componente `DevAccounts` en el frontend ni referencia a `import.meta.env.DEV` en `F/src`.
- **Base de datos y permisos de escritura** — **[ejecutado]** Consulta de solo lectura a la DB configurada en `.env`: `current_setting('neon.branch_id')` = `br-steep-cherry-b6ij7kdt`, `neon.endpoint_id` = `ep-little-morning-b6m0lt6s`, base `neondb`, PostgreSQL 18.7. **[código]** `B/README.md:35` afirma que `.env` apunta a la rama `production`; **[supuesto]** el ID comprobado corresponde a una rama de desarrollo, pero el nombre legible de la rama no se puede obtener por SQL (no se consultó la API de Neon). **[código]** `B/.env.neon.local` apunta a un Postgres local alternativo. El rol de la conexión de desarrollo es el owner de la base (no se reproduce aquí); ese rol puede escribir sin restricción aparente. **[código]** No se verificaron otros roles ni permisos en la DB de revisión.
- **Registro con celular ya existente** — **[código]** `registrarPaciente` llama directamente a `crearPacienteEnTx` (`B/src/modules/auth/application/auth-service.ts:107-122`), que siempre inserta un `Paciente` nuevo con `uuidv7()` (`B/src/modules/pacientes/application/servicio-pacientes.ts:34-49`). No hay búsqueda por celular ni deduplicación, y **no hay `UNIQUE` en `Paciente.celular`** (solo NOT NULL + CHECK de formato en `B/migrations/app/20261211T1226_init/migration.ts:169`, `:178-182`). Consecuencia: se crea un **segundo paciente con el mismo celular**, con su propia cuenta; el paciente creado por recepción se queda sin cuenta. Ambos caminos normalizan a `+591XXXXXXXX`, así que no hay "escape" por formato. Falla solo si el correo ya existe → `CORREO_YA_REGISTRADO` 409 (`auth-service.ts:161-166`). **[supuesto]** La búsqueda de recepción por celular devolverá ambos registros.

---

## 7. Frontend

### Pantallas y rutas por rol

**[código]** `F/src/App.tsx:71-145`. Públicas: `/` y `/login` (Login), `/registro` (Registro). Privadas: `/panel` (cualquier autenticado), `/agenda` (recepción/profesional/admin), `/pacientes` (recepción/profesional), `/configuracion` (admin), `/notificaciones` y `/reportes` (recepción/admin). `RutaPublica` redirige a `/panel` (paciente) o `/agenda` (resto) al estar autenticado (`:34-45`); `RutaPrivada` redirige a `/` si no hay sesión y a la ruta de inicio si el rol no está permitido (`:47-65`). **[código]** `state.desde` se guarda pero nunca se consume (`LoginPage.tsx:39-81`). Módulos del panel: paciente solo «Mis datos» → `/panel` (`PanelPage.tsx:31-38`); recepción 4 módulos (`:39-64`); profesional 2 (`:65-78`); admin 4 (`:79-104`). **[código]** `puedeCrear` solo para recepción/admin (`AgendaPage.tsx:208`, `:288-296`); en `CitaDrawer` `puedeGestion` excluye al profesional de confirmar/reprogramar/deshacer (`:113-123`, `:416`, `:522-531`), pero «Iniciar/Completar atención» no están condicionados (`:533-545`).

### Formularios: campo → regla de validación

**[código]** Reglas compartidas en `F/src/lib/validacionRegistro.ts`; se calculan en render y se muestran tras `onBlur` o submit, salvo que se indique.

| Formulario | Campo | Regla | Mensaje / comportamiento | Evidencia |
|---|---|---|---|---|
| Login | Correo | Requerido + regex `^[^\s@]+@[^\s@.]+(\.[^\s@.]+)*\.[A-Za-z]{2,}$` sobre trim+minúsculas | «Escribe tu correo electrónico.» / «Escribe un correo válido, por ejemplo nombre@correo.com» | `validacionRegistro.ts:47-49`, `:70-76`; `LoginPage.tsx:49`, `:52-57` |
| Login | Contraseña | Solo requerida (sin longitud en cliente) | «Escribe tu contraseña.» | `LoginPage.tsx:50`, `:52-57` |
| Registro | Nombre(s) / Apellido(s) | 2-60 caracteres, trim + colapso de espacios + NFC, solo letras con tildes/`'`/`-` | «Escribe tu nombre/apellido.»; «(de 2 a 60 caracteres)»; «usando solo letras.» | `validacionRegistro.ts:13`, `:18-20`, `:51-58`; `RegistroPage.tsx:182-206` |
| Registro | Celular | Solo dígitos; descarta `591` inicial; 8 dígitos `^[67]\d{7}$` | «Escribe tu celular.»; «Faltan N dígito(s).»; mensaje de celular boliviano; ayuda fija + contador `n/8` | `validacionRegistro.ts:3-11`, `:38-45`, `:60-68`; `RegistroPage.tsx:209-224` |
| Registro | Correo | Trim + minúsculas + misma regex que Login | Igual que Login | `validacionRegistro.ts:47-49`, `:70-76`; `RegistroPage.tsx:226-241` |
| Registro | Contraseña | Requerida, ≥8; ayuda en vivo «Al menos 8 caracteres» | «Escribe una contraseña.» / «…de al menos 8 caracteres.» | `validacionRegistro.ts:84-92`; `RegistroPage.tsx:243-270` |
| Registro | Confirmación | Requerida e igual a contraseña; se recalcula si cambia la contraseña | «Escribe la confirmación…» / «Las contraseñas no coinciden.» | `validacionRegistro.ts:94-98`; `RegistroPage.tsx:272-289` |
| Nueva cita (alta rápida) | Nombre / Apellido / Celular | Inline: ≥2 chars cada texto; celular `^[67]\d{7}$`; envía `+591` | «Escribe el nombre/apellido.»; «Escribe un celular válido…». **No reutiliza** `validacionRegistro.ts` | `NuevaCitaModal.tsx:161-173`, `:347-377` |
| Nueva cita | Tratamiento / Profesional / Fecha / Cupo | Tratamiento y cupo obligatorios para `listo`; slots dependen de tratamiento+fecha; `aria-pressed` en cupos | «Elige un tratamiento…», «No hay cupos libres…», «Ese cupo acaba de ocuparse…» | `NuevaCitaModal.tsx:72-74`, `:125-148`, `:188-214`, `:396-537` |
| Configuración | Nombre del tratamiento | Trim+colapso, ≥2, `maxLength=120` solo en crear | «Escribe el nombre del tratamiento.»; **solo en submit**, sin `error` en `Field` | `ConfiguracionPage.tsx:60-65`, `:77-80`, `:147`, `:155`, `:179` |
| Configuración | Duración | Entero 15-240 múltiplo de 15 (lista fija) | «La duración debe ser múltiplo de 15 (15 a 240).», solo en submit | `ConfiguracionPage.tsx:16-20`, `:64`, `:148-154`, `:180-186` |
| Búsqueda pacientes | Texto | Sin validación de formato; debounce 250 ms; contador `aria-live` | «No encontramos pacientes…» / «Aún no hay pacientes registrados.» | `PacientesPage.tsx:31-53`, `:148-226`; `api.ts:213-218` |
| Notificaciones | Estado / Desde / Hasta | Sin validación en cliente; recarga al cambiar | «Rango por fecha de creación (máx. 90 días).»; errores API vía `mensajeDeError` | `NotificacionesPage.tsx:16-21`, `:43-69`, `:105-125` |
| Reportes | Desde / Hasta | Sin validación en cliente del rango de 90 días | «Rango en hora de Bolivia (máx. 90 días). Sin datos de pacientes.» | `ReportesPage.tsx:18-20`, `:26-33`, `:70-79` |

**[código]** `RegistroPage` marca todos los campos tocados en submit, enfoca el primer inválido en orden fijo y también el primer campo con error del servidor (`RegistroPage.tsx:116-123`, `:138-139`). **Login no enfoca** el primer error (`LoginPage.tsx:68-69`). **[código]** `Field` centraliza `aria-invalid`, `aria-describedby` y `role="status" aria-live="polite"` (`F/src/components/ui/Field.tsx:19-24`, `:49-53`, `:71-81`). **[código]** Los botones de ojo tienen `aria-pressed` (`LoginPage.tsx:135`; `RegistroPage.tsx:257`, `:285`).

### Estados de carga, error y vacío

**[código]** Login/Registro: spinner en botón + `Alert` general + errores por campo (`LoginPage.tsx:104`, `:141-144`; `RegistroPage.tsx:179`, `:292-294`). Panel: `PantallaCarga` global, `return null` si no hay usuario (`App.tsx:16-32`; `PanelPage.tsx:111`). Agenda: skeletons, «Actualizando…», `Alert` con reintento, estados vacíos «Sin agenda generada»/«No hay citas…» (`AgendaPage.tsx:348-353`, `:376-391`, `:505-587`). Pacientes: skeletons con `aria-busy`, contador `aria-live`, `Alert` con reintento y «Limpiar búsqueda» (`PacientesPage.tsx:167-226`). Configuración: skeletons, tres `Alert`, «No hay tratamientos registrados.» (`ConfiguracionPage.tsx:139-168`). Notificaciones: solo texto «Cargando notificaciones» y «No hay notificaciones para este filtro.» (`NotificacionesPage.tsx:122-125`). Reportes: texto «Cargando reporte?», sin estado vacío para ocupación (`ReportesPage.tsx:82-85`, `:115-132`). `CitaDrawer` silencia el error al cargar notificaciones (`catch` → `[]`, `:74-85`). **[código]** Avisos de éxito de Agenda y Configuración no tienen `role`/`aria-live` (`AgendaPage.tsx:360-374`; `ConfiguracionPage.tsx:139`).

### Navegación con teclado

**[código]** `autoFocus` solo si `matchMedia('(pointer: fine)')` en Login/Registro (`LoginPage.tsx:22-23`, `:114`; `RegistroPage.tsx:34-35`, `:187`); buscador con `autoFocus` en el modal (`NuevaCitaModal.tsx:281-289`); **sin foco inicial en el Drawer** (`CitaDrawer.tsx:45-72`). **[código]** `Modal`/`Drawer` cierran con Escape y clic en overlay, bloquean `body.overflow`, pero **no hay focus trap ni restauración de foco**, y el overlay es un `<button>` tabulable (`Modal.tsx:23-52`, `:65-72`; `Drawer.tsx:14-40`, `:53-60`). **[ejecutado]** No hay `inert`/`tabIndex` en diálogos; `Select.tsx` y `DateField.tsx` sí gestionan foco pero **no se importan en ninguna pantalla**. **[código]** `aria-pressed` en selector timeline/lista y en cupos (`AgendaPage.tsx:477`, `:490`; `NuevaCitaModal.tsx:517`). **[código]** `index.css:110-146` solo desactiva `.animate-aparecer` con `prefers-reduced-motion`; no los spinners.

### Textos que prometen funciones inexistentes

**[código]** «Mensajes de WhatsApp por cita. Solo lectura.» (`NotificacionesPage.tsx:97`) — solo existe `GET /notificaciones`; no hay envío. «Cuando la clínica registre tu cita, podrás consultar aquí…» (`PanelPage.tsx:175-176`) — no hay vista de citas para paciente. «¿Olvidaste tu contraseña? Comunícate con recepción…» (`LoginPage.tsx:152`) — no hay recuperación. «El paciente recibe la hora de llegada, no la de inicio exacto.» (`NuevaCitaModal.tsx:221`) y «Al paciente se le muestra la hora de llegada…» (`CitaDrawer.tsx:369-370`) — no hay vista de paciente que muestre horarios. «Tu contraseña se guarda cifrada…» (`RegistroPage.tsx:326`) — el hashing es del backend, no verificable en cliente. «La agenda cubre los próximos 21 días» (`AgendaPage.tsx:539-540`) — no validable en el frontend. **[código]** `F/README.md:49`, `:70` anuncian «Cuentas de prueba»/`DevAccounts.tsx` inexistentes; `:53-56` contiene credenciales sembradas; `:96` afirma Lighthouse 100 sin evidencia en el repo; `:95` afirma verificación a 390 px sin artefactos. **[ejecutado]** No aparecen los textos «próximamente», «historial clínico», banner de cookies ni métricas falsas en `F/src`. **[ejecutado]** Mojibake (`?` literal en vez de tildes) en `LoginPage.tsx:50`, `:108`, `:125`, `:142`, `:152`; `RegistroPage.tsx:175`, `:229`, `:247`, `:326`; `PanelPage.tsx:34`, `:41`, `:176`; `NotificacionesPage.tsx:31`, `:85`, `:95`, `:119`, `:162`; `ReportesPage.tsx:61`, `:79`, `:88`, `:94`, `:113`; `NuevaCitaModal.tsx:168`, `:350`, `:357`; `CitaDrawer.tsx:328`.

### Autenticación en frontend (resumen)

**[código]** Token en variable de módulo, solo en memoria (`F/src/lib/token.ts:3-16`); `Authorization: Bearer` + `credentials: 'include'` (`api.ts:41-56`); refresco al montar, 1 min antes de expirar y al volver a la pestaña si quedan <5 min (`AuthContext.tsx:26-38`, `:62-71`, `:97-140`); reintento de red en 30 s (`:80-95`); una sola promesa de refresco en vuelo (`api.ts:132-146`); reintento transparente de un 401 (`api.ts:75-96`); cierre con `POST /auth/cierre` y limpieza local en `finally` (`api.ts:172-180`). `localStorage` solo para el tema (`ThemeToggle.tsx:4`, `:20-24`).

---

## 8. Pruebas y compilación

- [ejecutado] Backend `npx tsc --noEmit` → `TSC_EXIT=0`, sin errores (salida: `npm notice run ^"tsc^" --noEmit`). Fecha 2026-12-17.
- [ejecutado] Backend `npm test` (`vitest run`):
  ```
   RUN  v5.1.2 C:/Users/brian/Desktop/PPP IV/smile-haven-backend
   Test Files  1 passed (1)
        Tests  32 passed (32)
     Start at  01:57:36
     Duration  363ms (import 82%, transform 8%, tests 6%, worker 3%)
  ```
  `TEST_EXIT=0`.
- [ejecutado] Frontend `npm run build` (2026-12-17, ejecución anterior en el mismo workspace): `70 modules transformed`, `✓ built in 1.62s`, salida `dist/index.html` + `dist/assets/*`. No se repitió en esta pasada para no modificar archivos; el comando sigue siendo `tsc -b && vite build` (`F/package.json:8`).
- [código] Tests existentes: `B/tests/unit/registro.test.ts` (32 casos) y `B/tests/unit/casos-registro.json`; copia idéntica de los casos en `F/src/lib/casos-registro.json`. `B/tests/e2e/.gitkeep` y `B/tests/integration/.gitkeep` están vacíos.
- [código] El frontend no tiene script `test` (`F/package.json:6-11`).

---

## 9. Ejecución

- [código] Variables de entorno del backend (`B/src/config/env.ts:4-19`; nombres solamente): `NODE_ENV`, `PORT`, `CORS_ORIGIN`, `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`, `JWT_ACCESS_TTL_SECONDS`, `JWT_KEY_ID`, `REFRESH_TTL_DAYS`, `REFRESH_ABSOLUTE_TTL_DAYS`, `COOKIE_SECURE`, `WHATSAPP_API_URL`, `WHATSAPP_API_TOKEN`. Variables de seed: `SEED_RECEPCION_PASSWORD`, `SEED_ADMIN_PASSWORD`.
- [código] Variable del frontend (`F/src/vite-env.d.ts:4`, `F/src/lib/api.ts:14`): `VITE_API_URL` (default `http://localhost:3000`).
- [código] Pasos (`B/README.md:5-29`, `F/README.md:11-25`): copiar `.env.example` → `.env`, `npm install`; opcional `docker compose up -d` para Postgres local; `npm run db:migrate`, `npm run db:seed`, `npm run dev:api`, `npm run dev:worker`, `npm run dev:scheduler`; en otra terminal `npm install && npm run dev` en el frontend y abrir `http://localhost:5173`.
- [código] `npm run db:seed` exige `NODE_ENV=development` y las dos contraseñas de entorno; sin ellas falla con mensaje claro (`B/db/seeds/seed.ts:45-64`, `:185-190`).

---

## 10. Deuda y riesgos

- **[ejecutado + código] Riesgo crítico de runtime:** hoy la API y el worker referencian 13 columnas ausentes en la DB (`Paciente.apellido`, `.nombreCompleto`, `.nombreBusqueda`; `Tratamiento.activo`, `.actualizadoEn`, `.actualizadoPorCuentaId`; `Cita.atencionIniciadaEn`, `.atencionFinalizadaEn`, `.canceladaPorCuentaId`; `Notificacion.creadoEn`, `.intentos`, `.ultimoError`, `.proximoIntentoEn`). Ejemplos: `B/src/modules/pacientes/infra/paciente-repo.ts:22,27-28,65-71`; `B/src/modules/catalogo/application/catalogo-service.ts:36-40,77-98`; `B/src/modules/notificaciones/infra/notificaciones-repo.ts:41-52,74-79,100-141`; `B/src/modules/citas/infra/citas-repo.ts:66-69`. El comentario de "fallback" en `paciente-repo.ts:64` contradice el código: la consulta raw usa directamente las columnas inexistentes.
- [ejecutado + código] Prioridad de hand-off: aplicar/regularizar las dos migraciones pendientes (la manual `20261216T1200…` debe regenerarse con snapshot oficial) antes de dar por funcional el sistema; o revertir código/contrato al estado de la DB.
- [código] Sin TODO/FIXME literales; la deuda está en documentación y código incompleto.
- [código] `B/src/entrypoints/scheduler.ts:1-3` es un comentario sin implementación.
- [código] No existe el proyector de eventos `cita.*` → `Notificacion`: `procesarLoteOutbox`/`crearNotificacion` están definidos pero nunca se llaman (`B/src/shared/outbox/outbox.ts:43-107`, `B/src/modules/notificaciones/infra/notificaciones-repo.ts:93-102`).
- [código] El worker usa `EnviadorWhatsAppNoConfigurado` (`B/src/entrypoints/worker.ts:7`): toda notificación pendiente falla en el primer intento.
- [código] `Modal`/`Drawer` sin focus trap ni restauración de foco (`F/src/components/ui/Modal.tsx:23-52`, `Drawer.tsx:14-40`); `Select.tsx`/`DateField.tsx` gestionan foco pero no se usan.
- [código] Limitador de fallos de login en memoria y contador por IP no se limpia tras éxito (`B/src/modules/auth/infra/rate-limiter.ts:12-13`, `:51-53`).
- [código] `GET /disponibilidad?excluirCitaId=` se usa sin verificar titularidad (`B/src/modules/disponibilidad/application/disponibilidad-service.ts:84`).
- [código] `B/docs/api/README.md:3` anuncia `openapi.yaml` que no existe.
- [código] `B/docs/adr/0003-prisma-8-candidato.md:3,10-11` sigue abierta: Prisma 8 en RC y pendiente de confirmar índices parciales, CHECK y restricciones de exclusión.
- [código] Scripts temporales `B/ops/tmp-smoke.ts` y `B/ops/tmp-check.ts` no están en los scripts de `B/package.json`; el primero contiene credencial fija y fecha de prueba fija (ver hallazgos de secretos).
- [código] `B/README.md:35,47,49` describe otra rama y un estado de migraciones/seed que no coincide con lo verificado (ver §4 y §6).
- [código] `docs/estado-actual.md:113-114` está desactualizado: dice que no existen notificaciones/reportes/configuración.
- [código] Textos con codificación dañada (`?` en lugar de tildes) en varios archivos, p. ej. `B/src/modules/auth/http/routes.ts:32-39`, `F/src/pages/NotificacionesPage.tsx:152`, `B/src/modules/reportes/application/reportes-service.ts:19,31,35`.
- [ejecutado] Hand-off incompleto: dos migraciones pendientes y sin smoke posterior.

### Lo que NO se pudo verificar

- [ejecutado] No se aplicaron migraciones ni se ejecutaron pruebas E2E/manuales contra la API en vivo o el navegador en esta pasada.
- [ejecutado] No se verificó la base de datos de revisión: no se comprobó si existen o no las cuentas sembradas allí.
- [ejecutado] No se obtuvo el nombre legible de la rama de Neon por SQL (solo el ID `neon.branch_id`); para confirmarlo haría falta la consola/API de Neon.
- [ejecutado] No se verificaron otros roles/usuarios de base de datos además del indicado en la configuración de desarrollo.
- [ejecutado] No se revisó el contenido del documento `Diagramas_Smile_Haven_Dental.docx` ni el diseño original fuera de los ADR/README del repositorio.
- [ejecutado] No hay historial de Git (no existe repositorio), por lo que no se pudo auditar qué cambios son nuevos.

### Hallazgos de secretos (solo ruta y tipo, sin valores)

- [ejecutado] `B/.env` — cadena de conexión a base de datos, secreto de firma JWT, token de proveedor de mensajería.
- [ejecutado] `B/.env.neon.local` — cadena de conexión y secretos de entorno local alternativo.
- [código] `F/README.md:53-56` — contraseñas literales de cuentas sembradas (tipo: credenciales).
- [código] `B/ops/tmp-smoke.ts:75-84` — credencial literal fija en código (tipo: credencial); `:97-105` crea paciente de prueba con celular fijo (tipo: dato personal de prueba).
- [código] `B/.env.example` — marcadores de reemplazo (no secretos reales).
- [ejecutado] No existe `.env` en `F/`.
