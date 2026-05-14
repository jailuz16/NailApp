# Diseño Técnico: Nail Salon Booking

## Resumen

Aplicación móvil para agendamiento de citas en un salón de uñas, construida con **Expo React Native** y **SQLite local** (`expo-sqlite`). La app opera completamente offline: el catálogo de servicios, la disponibilidad y las citas se almacenan en la base de datos embebida del dispositivo. El flujo principal es: Catálogo → Calendario de disponibilidad → Confirmación → Mis Citas.

---

## Arquitectura

### Visión General

La arquitectura sigue un patrón de **capas desacopladas** con separación clara entre UI, lógica de negocio y persistencia:

```
┌─────────────────────────────────────────────────────┐
│                   UI Layer (React Native)            │
│  HomeScreen │ CalendarScreen │ BookingScreen │ MyApp │
└──────────────────────┬──────────────────────────────┘
                       │ hooks / context
┌──────────────────────▼──────────────────────────────┐
│               Business Logic Layer                   │
│  Service_Catalog │ Availability_Engine               │
│  Booking_Manager │ Notification_Manager              │
└──────────────────────┬──────────────────────────────┘
                       │ async calls
┌──────────────────────▼──────────────────────────────┐
│               Data Access Layer                      │
│  DatabaseService (expo-sqlite wrapper)               │
│  Migrations │ Seed Data │ Query Helpers              │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│               SQLite (expo-sqlite)                   │
│  Archivo local en el dispositivo                     │
└─────────────────────────────────────────────────────┘
```

### Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | Expo SDK 51+ / React Native |
| Navegación | Expo Router (file-based routing) |
| Base de datos | expo-sqlite (SQLite embebido) |
| Estado global | React Context + useReducer |
| Notificaciones | expo-notifications |
| Fechas | date-fns |
| Estilos | StyleSheet nativo + constantes de tema |
| Testing | Jest + React Native Testing Library + fast-check (PBT) |

### Estructura de Directorios

```
app/
├── (tabs)/
│   ├── index.tsx          # HomeScreen - Catálogo de servicios
│   ├── my-appointments.tsx # Mis Citas
│   └── _layout.tsx        # Tab navigator
├── booking/
│   ├── calendar.tsx       # CalendarScreen - Disponibilidad
│   ├── confirm.tsx        # BookingScreen - Confirmación
│   └── success.tsx        # SuccessScreen - Cita confirmada
└── _layout.tsx            # Root layout

src/
├── modules/
│   ├── service-catalog/
│   │   ├── ServiceCatalog.ts
│   │   └── types.ts
│   ├── availability-engine/
│   │   ├── AvailabilityEngine.ts
│   │   └── types.ts
│   ├── booking-manager/
│   │   ├── BookingManager.ts
│   │   └── types.ts
│   └── notification-manager/
│       ├── NotificationManager.ts
│       └── types.ts
├── database/
│   ├── DatabaseService.ts  # Singleton wrapper expo-sqlite
│   ├── migrations.ts       # Creación de esquema
│   ├── seed.ts             # Datos iniciales
│   └── queries/
│       ├── services.ts
│       ├── slots.ts
│       ├── appointments.ts
│       └── config.ts
├── context/
│   └── AppContext.tsx
├── hooks/
│   ├── useServiceCatalog.ts
│   ├── useAvailability.ts
│   └── useBookings.ts
└── constants/
    ├── theme.ts
    └── config.ts
```

---

## Componentes e Interfaces

### DatabaseService

Singleton que encapsula todas las operaciones sobre `expo-sqlite`. Expone métodos tipados para cada entidad.

```typescript
interface IDatabaseService {
  initialize(): Promise<void>;
  getServices(): Promise<Service[]>;
  getCategories(): Promise<Category[]>;
  getSlotsForDate(serviceId: number, date: string): Promise<Slot[]>;
  getAvailableDays(serviceId: number, fromDate: string, days: number): Promise<string[]>;
  createAppointment(data: CreateAppointmentInput): Promise<Appointment>;
  getAppointments(): Promise<Appointment[]>;
  cancelAppointment(id: number): Promise<void>;
  releaseSlot(slotId: number): Promise<void>;
  getSalonConfig(): Promise<SalonConfig>;
  markDayUnavailable(date: string): Promise<void>;
}
```

### Service_Catalog

Módulo de solo lectura que expone el catálogo de servicios desde la DB.

```typescript
interface IServiceCatalog {
  getCategories(): Promise<Category[]>;
  getServicesByCategory(categoryId: number): Promise<Service[]>;
  getAllServices(): Promise<Service[]>;
}
```

### Availability_Engine

Módulo de cálculo puro. Determina qué días y slots están disponibles dado un servicio y rango de fechas.

```typescript
interface IAvailabilityEngine {
  getAvailableDays(serviceId: number, fromDate: Date, rangeDays: number): Promise<Date[]>;
  getSlotsForDay(serviceId: number, date: Date): Promise<Slot[]>;
  isSlotAvailable(slotId: number): Promise<boolean>;
}
```

### Booking_Manager

Módulo transaccional que gestiona el ciclo de vida completo de una cita.

```typescript
interface IBookingManager {
  createAppointment(input: CreateAppointmentInput): Promise<AppointmentResult>;
  getAppointments(): Promise<Appointment[]>;
  cancelAppointment(id: number, force?: boolean): Promise<CancelResult>;
}

type AppointmentResult =
  | { success: true; appointment: Appointment }
  | { success: false; reason: 'slot_taken' | 'db_error'; availableSlots?: Slot[] };

type CancelResult =
  | { success: true }
  | { success: false; reason: 'late_cancel_warning' | 'db_error' };
```

### Notification_Manager

Módulo que programa notificaciones locales usando `expo-notifications`.

```typescript
interface INotificationManager {
  scheduleReminder(appointment: Appointment): Promise<string>; // returns notificationId
  cancelReminder(notificationId: string): Promise<void>;
  requestPermissions(): Promise<boolean>;
}
```

---

## Modelos de Datos

### Diagrama Entidad-Relación

```
┌──────────────┐       ┌──────────────┐
│  categories  │       │   services   │
│──────────────│       │──────────────│
│ id (PK)      │◄──────│ category_id  │
│ name         │       │ id (PK)      │
│ display_order│       │ name         │
└──────────────┘       │ description  │
                       │ duration_min │
                       │ price        │
                       │ is_active    │
                       └──────┬───────┘
                              │
                       ┌──────▼───────┐
                       │    slots     │
                       │──────────────│
                       │ id (PK)      │
                       │ service_id   │
                       │ date         │
                       │ start_time   │
                       │ end_time     │
                       │ is_available │
                       └──────┬───────┘
                              │
                       ┌──────▼───────┐
                       │ appointments │
                       │──────────────│
                       │ id (PK)      │
                       │ slot_id (FK) │
                       │ service_id   │
                       │ client_name  │
                       │ client_phone │
                       │ status       │
                       │ notif_id     │
                       │ created_at   │
                       │ updated_at   │
                       └──────────────┘

┌──────────────────────┐    ┌──────────────────────┐
│   salon_config       │    │  unavailable_days    │
│──────────────────────│    │──────────────────────│
│ id (PK)              │    │ id (PK)              │
│ key                  │    │ date (UNIQUE)        │
│ value                │    │ reason               │
└──────────────────────┘    └──────────────────────┘
```

### Esquema SQL Completo

```sql
-- Categorías de servicios
CREATE TABLE IF NOT EXISTS categories (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  name          TEXT    NOT NULL UNIQUE,
  display_order INTEGER NOT NULL DEFAULT 0
);

-- Servicios del catálogo
CREATE TABLE IF NOT EXISTS services (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  category_id   INTEGER NOT NULL REFERENCES categories(id),
  name          TEXT    NOT NULL,
  description   TEXT,
  duration_min  INTEGER NOT NULL DEFAULT 60,
  price         REAL,
  is_active     INTEGER NOT NULL DEFAULT 1  -- 0 = inactivo
);

-- Slots de disponibilidad (generados por Availability_Engine)
CREATE TABLE IF NOT EXISTS slots (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  service_id   INTEGER NOT NULL REFERENCES services(id),
  date         TEXT    NOT NULL,  -- ISO 8601: YYYY-MM-DD
  start_time   TEXT    NOT NULL,  -- HH:MM
  end_time     TEXT    NOT NULL,  -- HH:MM
  is_available INTEGER NOT NULL DEFAULT 1,
  UNIQUE(service_id, date, start_time)
);

-- Citas agendadas
CREATE TABLE IF NOT EXISTS appointments (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  slot_id         INTEGER NOT NULL REFERENCES slots(id),
  service_id      INTEGER NOT NULL REFERENCES services(id),
  client_name     TEXT    NOT NULL,
  client_phone    TEXT,
  status          TEXT    NOT NULL DEFAULT 'confirmed'
                  CHECK(status IN ('confirmed', 'cancelled')),
  notification_id TEXT,
  created_at      TEXT    NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT    NOT NULL DEFAULT (datetime('now'))
);

-- Configuración del salón (clave-valor)
CREATE TABLE IF NOT EXISTS salon_config (
  id    INTEGER PRIMARY KEY AUTOINCREMENT,
  key   TEXT    NOT NULL UNIQUE,
  value TEXT    NOT NULL
);

-- Días no disponibles (feriados, cierres)
CREATE TABLE IF NOT EXISTS unavailable_days (
  id     INTEGER PRIMARY KEY AUTOINCREMENT,
  date   TEXT NOT NULL UNIQUE,  -- ISO 8601: YYYY-MM-DD
  reason TEXT
);
```

### Datos Semilla (Seed)

```typescript
// Configuración inicial del salón
const SALON_CONFIG = [
  { key: 'working_days', value: '1,2,3,4,5,6' },  // Lun-Sáb (0=Dom)
  { key: 'open_time',    value: '09:00' },
  { key: 'close_time',   value: '18:00' },
  { key: 'slot_duration_min', value: '60' },
];

// Categorías
const CATEGORIES = [
  { name: 'Uñas Manos', display_order: 1 },
  { name: 'Uñas Pies',  display_order: 2 },
];

// Servicios - Uñas Manos
const HAND_SERVICES = [
  'Manos Tradicional',
  'Semi-permanente',
  'Jelly Tips',
  'Sistema de uñas acrílicas',
  'Sistema en resina',
  'Sistema Poly Gel',
  'Mantenimiento de sistema',
  'Retiro y Garantía',
];

// Servicios - Uñas Pies
const FOOT_SERVICES = [
  'Pies Tradicional',
  'Pies Semi-permanente',
];
```

### Tipos TypeScript

```typescript
export interface Category {
  id: number;
  name: string;
  display_order: number;
}

export interface Service {
  id: number;
  category_id: number;
  name: string;
  description?: string;
  duration_min: number;
  price?: number;
  is_active: boolean;
}

export interface Slot {
  id: number;
  service_id: number;
  date: string;        // YYYY-MM-DD
  start_time: string;  // HH:MM
  end_time: string;    // HH:MM
  is_available: boolean;
}

export interface Appointment {
  id: number;
  slot_id: number;
  service_id: number;
  client_name: string;
  client_phone?: string;
  status: 'confirmed' | 'cancelled';
  notification_id?: string;
  created_at: string;
  updated_at: string;
  // Joined fields
  service_name?: string;
  slot_date?: string;
  slot_start_time?: string;
}

export interface SalonConfig {
  working_days: number[];   // [1,2,3,4,5,6]
  open_time: string;        // "09:00"
  close_time: string;       // "18:00"
  slot_duration_min: number;
}

export interface CreateAppointmentInput {
  slot_id: number;
  service_id: number;
  client_name: string;
  client_phone?: string;
}
```

---

## Flujo de Navegación

```
App Start
    │
    ▼
DatabaseService.initialize()
    │
    ├─ Error ──► ErrorScreen (mensaje crítico)
    │
    └─ OK ──► Tab Navigator
                  │
          ┌───────┴────────┐
          │                │
     [Catálogo]       [Mis Citas]
     HomeScreen      MyAppointmentsScreen
          │                │
          │ selecciona      │ selecciona cita
          │ servicio        │ confirmada
          ▼                ▼
    CalendarScreen    AppointmentDetailScreen
          │                │
          │ selecciona      │ cancela
          │ slot            ▼
          ▼           CancelConfirmModal
    BookingConfirmScreen
          │
          │ confirma
          ▼
    SuccessScreen
          │
          └──► HomeScreen (reset stack)
```

### Parámetros de Navegación

```typescript
// Expo Router - tipos de rutas
type AppRoutes = {
  '/': undefined;
  '/my-appointments': undefined;
  '/booking/calendar': { serviceId: number; serviceName: string };
  '/booking/confirm': { slotId: number; serviceId: number; date: string; time: string };
  '/booking/success': { appointmentId: number };
};
```

---

## Pantallas Principales

### HomeScreen — Catálogo de Servicios

- Muestra categorías como secciones con `SectionList`
- Cada servicio es un `ServiceCard` con nombre, duración y precio
- Al tocar un servicio navega a `CalendarScreen` con `serviceId`
- Maneja estado de carga y error con retry

### CalendarScreen — Disponibilidad

- Calendario mensual con días habilitados/deshabilitados
- Días disponibles: fondo de color primario del salón
- Días sin slots o pasados: gris, no interactivos
- Al seleccionar día muestra lista de slots en panel inferior
- Slots ocupados aparecen tachados/grises

### BookingConfirmScreen — Confirmación

- Resumen: nombre del servicio, fecha, hora
- Formulario: nombre del cliente (requerido), teléfono (opcional)
- Botón "Confirmar Cita" → llama a `Booking_Manager.createAppointment()`
- Si slot ya fue tomado: muestra alerta y regresa a `CalendarScreen`

### MyAppointmentsScreen — Mis Citas

- Lista de citas ordenadas por fecha ascendente
- Tabs o filtros: "Próximas" / "Canceladas"
- Cada cita muestra: servicio, fecha, hora, estado
- Citas confirmadas tienen botón "Cancelar"
- Si cancelación es en menos de 2 horas: modal de advertencia

---

## Manejo de Errores

| Escenario | Comportamiento |
|-----------|---------------|
| DB no inicializa | Pantalla de error crítico, bloquea navegación |
| Catálogo no carga | Mensaje inline con botón "Reintentar" |
| Sin disponibilidad en 60 días | Mensaje informativo + sugerencia de contacto |
| Slot tomado al confirmar | Alerta + regreso a calendario con slots actualizados |
| Cancelación tardía (< 2h) | Modal de advertencia con confirmación explícita |
| Error genérico de DB | Toast de error + log en consola |

### Estrategia de Errores en la Capa de Datos

```typescript
// Todos los métodos del DatabaseService retornan Result types
type DbResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: string; code: 'NOT_FOUND' | 'CONSTRAINT' | 'UNKNOWN' };
```

---

## Propiedades de Corrección

*Una propiedad es una característica o comportamiento que debe mantenerse verdadero en todas las ejecuciones válidas del sistema — esencialmente, una declaración formal sobre lo que el sistema debe hacer. Las propiedades sirven como puente entre las especificaciones legibles por humanos y las garantías de corrección verificables por máquina.*


### Propiedad 1: Agrupación del catálogo por categoría

*Para cualquier* conjunto de servicios con `category_id` válido, la función de agrupación del `Service_Catalog` debe retornar exactamente las categorías "Uñas Manos" y "Uñas Pies", y cada servicio debe aparecer en exactamente una categoría.

**Valida: Requisito 1.1**

---

### Propiedad 2: Rango de días disponibles

*Para cualquier* fecha de inicio y configuración de salón válida, todos los días retornados por `Availability_Engine.getAvailableDays()` deben estar estrictamente dentro del rango `[fromDate, fromDate + 60 días]` y nunca incluir fechas anteriores a la fecha actual.

**Valida: Requisitos 2.1, 2.3**

---

### Propiedad 3: Slots corresponden al día seleccionado

*Para cualquier* día disponible y servicio, los slots retornados por `Availability_Engine.getSlotsForDay()` deben ser exactamente los registros con `is_available = true` en la tabla `slots` para esa combinación de `service_id` y `date`.

**Valida: Requisito 2.4**

---

### Propiedad 4: Round-trip de creación de cita

*Para cualquier* input válido de cita (nombre de cliente no vacío, slot disponible, servicio existente), después de que `Booking_Manager.createAppointment()` retorna éxito, consultar esa cita en la DB debe retornar `status = "confirmed"` y los mismos datos de entrada.

**Valida: Requisito 3.2**

---

### Propiedad 5: Slot ocupado rechaza nueva reserva

*Para cualquier* slot que ya tiene una cita con `status = "confirmed"`, intentar crear otra cita sobre ese mismo slot debe retornar `{ success: false, reason: 'slot_taken' }` y no modificar el estado de la DB.

**Valida: Requisito 3.4**

---

### Propiedad 6: Cancelación libera el slot

*Para cualquier* cita con `status = "confirmed"`, después de que `Booking_Manager.cancelAppointment()` retorna éxito, la cita debe tener `status = "cancelled"` y el slot asociado debe tener `is_available = true` en la DB.

**Valida: Requisito 4.4**

---

### Propiedad 7: Ordenamiento ascendente de citas

*Para cualquier* conjunto de citas en la DB (insertadas en cualquier orden), `Booking_Manager.getAppointments()` debe retornarlas ordenadas por fecha del slot de forma ascendente.

**Valida: Requisito 4.2**

---

### Propiedad 8: Advertencia de cancelación tardía

*Para cualquier* cita cuyo `slot.start_time` esté a menos de 2 horas de la hora actual, llamar a `Booking_Manager.cancelAppointment(id)` sin `force = true` debe retornar `{ success: false, reason: 'late_cancel_warning' }` sin modificar la DB.

**Valida: Requisito 4.5**

---

### Propiedad 9: Persistencia de citas tras reconexión

*Para cualquier* conjunto de citas creadas en una sesión de DB, después de cerrar y reabrir la conexión a la base de datos SQLite, todas las citas deben seguir existiendo con exactamente los mismos datos.

**Valida: Requisito 5.4**

---

### Propiedad 10: Slots generados dentro de configuración del salón

*Para cualquier* configuración válida de salón (días laborables, `open_time`, `close_time`, `slot_duration_min`), todos los slots generados por `Availability_Engine` deben tener su fecha en un día laborable configurado y su `start_time` dentro del rango `[open_time, close_time)`.

**Valida: Requisitos 6.2, 6.3**

---

### Propiedad 11: Slots generados son contiguos y no solapados

*Para cualquier* rango horario válido y duración de slot, los slots generados para un día deben ser contiguos (el `end_time` de un slot es igual al `start_time` del siguiente), no solaparse entre sí, y cubrir exactamente el rango de `open_time` a `close_time`.

**Valida: Requisito 6.3**

---

### Propiedad 12: Días no disponibles excluidos del calendario

*Para cualquier* fecha registrada en la tabla `unavailable_days`, `Availability_Engine.getAvailableDays()` no debe incluir esa fecha en sus resultados, independientemente de si tiene slots configurados.

**Valida: Requisito 6.5**

---

## Estrategia de Testing

### Enfoque Dual

La estrategia combina tests de ejemplo y tests basados en propiedades para cobertura completa:

| Tipo | Herramienta | Propósito |
|------|------------|-----------|
| Unit / Ejemplo | Jest + React Native Testing Library | Comportamientos específicos, UI, navegación |
| Property-Based | Jest + **fast-check** | Propiedades universales (Propiedades 1–12) |
| Integración | Jest + expo-sqlite en memoria | Inicialización de DB, seed data |
| Smoke | Jest | Esquema de tablas, configuración inicial |

### Configuración de Tests de Propiedades

```typescript
// Cada property test usa fast-check con mínimo 100 iteraciones
import * as fc from 'fast-check';

// Ejemplo: Propiedad 4 - Round-trip de creación de cita
it('Property 4: round-trip de creación de cita', async () => {
  // Feature: nail-salon-booking, Property 4: round-trip de creación de cita
  await fc.assert(
    fc.asyncProperty(
      fc.record({
        client_name: fc.string({ minLength: 1 }),
        client_phone: fc.option(fc.string()),
      }),
      async ({ client_name, client_phone }) => {
        const slot = await createAvailableSlot();
        const result = await bookingManager.createAppointment({
          slot_id: slot.id,
          service_id: slot.service_id,
          client_name,
          client_phone: client_phone ?? undefined,
        });
        expect(result.success).toBe(true);
        if (result.success) {
          const saved = await db.getAppointmentById(result.appointment.id);
          expect(saved?.status).toBe('confirmed');
          expect(saved?.client_name).toBe(client_name);
        }
      }
    ),
    { numRuns: 100 }
  );
});
```

### Generadores Arbitrarios Clave

```typescript
// Generador de configuración de salón válida
const arbSalonConfig = fc.record({
  working_days: fc.subarray([1, 2, 3, 4, 5, 6], { minLength: 1 }),
  open_time: fc.integer({ min: 7, max: 11 }).map(h => `${h.toString().padStart(2,'0')}:00`),
  close_time: fc.integer({ min: 16, max: 20 }).map(h => `${h.toString().padStart(2,'0')}:00`),
  slot_duration_min: fc.constantFrom(30, 45, 60, 90),
});

// Generador de fecha futura (próximos 60 días)
const arbFutureDate = fc.integer({ min: 1, max: 60 })
  .map(days => addDays(new Date(), days));

// Generador de nombre de cliente válido
const arbClientName = fc.string({ minLength: 1, maxLength: 100 })
  .filter(s => s.trim().length > 0);
```

### Cobertura por Módulo

| Módulo | Tests de Ejemplo | Tests de Propiedad |
|--------|-----------------|-------------------|
| Service_Catalog | 1.2, 1.3, 1.4, 1.5 | Propiedad 1 |
| Availability_Engine | 2.2, 2.5 | Propiedades 2, 3, 10, 11, 12 |
| Booking_Manager | 3.3, 3.5, 4.1, 4.3, 5.3 | Propiedades 4, 5, 6, 7, 8, 9 |
| DatabaseService | 5.2 (integración), 5.1, 6.1 (smoke) | Propiedad 9 |
| NotificationManager | 3.5 (mock) | — |

### Tests de Smoke e Integración

```typescript
// Smoke: esquema de DB
it('smoke: todas las tablas requeridas existen', async () => {
  await db.initialize();
  const tables = await db.getTableNames();
  expect(tables).toContain('categories');
  expect(tables).toContain('services');
  expect(tables).toContain('slots');
  expect(tables).toContain('appointments');
  expect(tables).toContain('salon_config');
  expect(tables).toContain('unavailable_days');
});

// Integración: seed data
it('integración: catálogo inicial cargado correctamente', async () => {
  await db.initialize();
  const categories = await db.getCategories();
  expect(categories).toHaveLength(2);
  expect(categories.map(c => c.name)).toContain('Uñas Manos');
  expect(categories.map(c => c.name)).toContain('Uñas Pies');
  const handServices = await db.getServicesByCategory('Uñas Manos');
  expect(handServices).toHaveLength(8);
});
```
