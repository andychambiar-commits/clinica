# Estado actual del proyecto — Smile Haven Dental

Fecha de corte: 2026-12-16  
Workspace: `C:\Users\brian\Desktop\PPP IV` (sin repositorio Git; no hay historial/diff confiable de cambios previos).

## 1. Resumen del producto

Smile Haven Dental es un sistema de gestión para clínica dental (Santa Cruz, Bolivia). Stack:

- **Frontend:** React 19 + TypeScript + Vite 7 + Tailwind CSS v4 (`smile-haven-frontend/`).
- **Backend:** Fastify + TypeScript + Prisma 8 + Postgres (`smile-haven-backend/`).
- **Auth:** JWT de acceso en memoria (frontend) + refresh token en cookie HttpOnly con rotación.

Regla de agenda acordada: bloque de **45 min de atención + 15 min llegada + 15 min salida** (margen total 30 min). El paciente ve la hora de llegada; la atención inicia 15 min después.

## 2. Lo implementado hasta ahora

### 2.1 Frontend

- **Acceso y sesión**
  - Login (`POST /auth/sesiones`), registro de paciente, refresco automático, cierre de sesión.
  - Manejo de errores por código estable (`ApiError`) y mensajes en español.
  - Rutas protegidas por rol (`RutaPrivada`) y redirección por rol.
- **Panel por rol** (`/panel`)
  - Muestra módulos disponibles según rol (paciente/recepción/profesional/admin).
- **Agenda** (`/agenda`, roles: recepción, profesional, admin)
  - Vista de día con navegación por fecha y acceso rápido a “Hoy”.
  - Dos vistas: **Timeline** (por profesional) y **Lista**.
  - Filtros por profesional, estado y búsqueda por paciente/código/tratamiento.
  - Resumen por estado y estados vacíos/carga/error.
  - Alta de cita (modal): búsqueda/selección de paciente, registro rápido de paciente, selección de tratamiento/profesional/fecha/cupo disponible.
  - Ficha de cita (drawer): detalle, confirmación/ajuste de duración, reprogramación, cancelación/deshacer, iniciar/completar atención.
  - Usa endpoints: `/agenda`, `/disponibilidad`, `/tratamientos`, `/profesionales`, `/pacientes`, `/citas/*`.
- **Pacientes** (`/pacientes`, roles: recepción, profesional) — *módulo nuevo, consulta*
  - Búsqueda por nombre o celular (debounce), listado (hasta 20), acción de llamar.
  - Estados de carga, error, vacío y contador de resultados.
  - Enlace a Agenda para registrar pacientes (el alta se mantiene en el flujo de “Nueva cita”).
- **UI/infra frontend**
  - Tema claro/oscuro, componentes base (Button/Field/Modal/Drawer/Select/Alert), layout consistente.
  - Corrección de build: tipado de evento teclado en `src/components/ui/Select.tsx` (conflicto DOM/React) que bloqueaba `tsc`.

### 2.2 Backend (ajustes realizados para soportar reglas)

- **Regla de anticipación (12 h) para reprogramar/cancelar**
  - Recepción y profesional: solo pueden reprogramar/cancelar si faltan **≥ 12 horas** para la hora de llegada (`inicioEn`).
  - Admin: **exento** (sin límite de anticipación), por decisión actual.
  - Código de error nuevo: `ANTICIPACION_INSUFICIENTE` (409).
  - Aplicado en servicio de citas (`reprogramarCita`, `cancelarCita`) y expuesto por rutas.
- **Permisos por rol en citas (backend)**
  - Crear cita (`POST /citas`): recepción, admin.
  - Confirmar/ajustar duración: recepción, admin.
  - Reprogramar/cancelar: recepción, profesional, admin (sujeto a anticipación para recepción/profesional).
  - Deshacer cancelación: recepción, admin.
  - Iniciar/completar atención: recepción, profesional, admin.
- **Frontend alineado a permisos**
  - Profesional: ve toda la agenda, **no** ve botón “Nueva cita”, puede reprogramar/cancelar (con aviso de 12 h) e iniciar/completar atención; no confirma/ajusta duración ni deshace cancelación.
  - Recepción/admin: gestión completa (recepción sujeta a 12 h para mover/cancelar; admin sin límite).

## 3. Archivos principales tocados/creados (esta iteración)

- Frontend:
  - `smile-haven-frontend/src/pages/PacientesPage.tsx` (nuevo)
  - `smile-haven-frontend/src/App.tsx` (ruta `/pacientes`)
  - `smile-haven-frontend/src/pages/AgendaPage.tsx` (nav + permisos de creación)
  - `smile-haven-frontend/src/components/agenda/CitaDrawer.tsx` (permisos + regla 12 h en UI)
  - `smile-haven-frontend/src/pages/PanelPage.tsx` (módulos/enlaces)
  - `smile-haven-frontend/src/lib/errors.ts` (mapeo errores)
  - `smile-haven-frontend/src/components/ui/Select.tsx` (fix tipos)
  - `smile-haven-frontend/README.md` (actualizado)
- Backend:
  - `smile-haven-backend/src/modules/citas/http/routes.ts`
  - `smile-haven-backend/src/modules/citas/application/citas-service.ts`
  - `smile-haven-backend/src/shared/errors/app-error.ts`
- Documentación:
  - `docs/estado-actual.md` (este archivo)

## 4. Cómo ejecutar

### Backend
```bash
cd smile-haven-backend
docker compose up -d
npm install
# configurar .env (ver .env.example / README)
npm run db:migrate
npm run db:seed
npm run dev:api
```

### Frontend
```bash
cd smile-haven-frontend
npm install
# .env: VITE_API_URL=http://localhost:3000 (por defecto)
npm run dev
```
Abrir `http://localhost:5173`. Cuentas seed: `recepcion@smilehaven.bo` / `admin@smilehaven.bo` (contraseñas según seed/.env).

## 5. Verificación realizada

- `smile-haven-frontend`: `npm run build` ✅ (incluye `tsc -b`).
- `smile-haven-backend`: `npx tsc --noEmit` ✅.
- `smile-haven-backend`: `npm test` (vitest) ⚠️ no hay archivos de prueba (`No test files found`).
- No se ejecutaron pruebas E2E manuales contra API en esta sesión.

## 6. Pendientes / riesgos conocidos

- **Sin Git/historial** en las carpetas: no se pudo auditar diff de cambios previos.
- **Sin suite automatizada** (backend sin tests; frontend sin script de test).
- **Portal paciente** pendiente: el panel muestra módulos, pero faltan/están incompletos endpoints como `GET /citas/mias` y `GET/PATCH /pacientes/yo` (README los menciona; rutas no implementadas).
- **Pacientes (alta):** registro rápido existe en “Nueva cita”; no hay pantalla de alta/edición independiente. Riesgo de integridad: alta de paciente sin clave de idempotencia y sin restricción única de celular (posibles duplicados en doble envío concurrente).
- **Permisos agenda:** el profesional ve la agenda completa (no hay vínculo cuenta↔profesional en el modelo).
- **Módulos no implementados en frontend:** cobros, reportes, configuración, notificaciones (cobros pospuesto por ahora).
- **Backend sin endpoints de escritura** para catálogo/configuración (solo GET tratamientos/profesionales). Notificaciones no expone API (solo worker/outbox). No existe módulo de reportes ni de cobros.
- **Imagen de referencia** (`@image.png`) no pudo ser leída por el modelo; se siguió la definición acordada en texto.
