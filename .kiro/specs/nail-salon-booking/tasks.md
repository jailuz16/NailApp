# Plan de Implementación: Nail Salon Booking

## Resumen

Implementación incremental de la app de agendamiento para salón de uñas con Expo React Native, SQLite local (`expo-sqlite`), Expo Router y notificaciones locales. Las tareas siguen el flujo: capa de datos → lógica de negocio → pantallas → integración final.

---

## Tareas

- [ ] 1. Configurar estructura del proyecto y capa de base de datos
  - [ ] 1.1 Crear estructura de directorios y tipos TypeScript base
    - Crear los directorios `src/modules/`, `src/database/queries/`, `src/context/`, `src/hooks/`, `src/constants/`
    - Crear `src/database/queries/services.ts`, `slots.ts`, `appointments.ts`, `config.ts` como archivos vacíos con exports tipados
    - Definir todos los tipos en `src/modules/service-catalog/types.ts`, `availability-engine/types.ts`, `booking-manager/types.ts`, `notification-manager/types.ts`
    - Definir el tipo `DbResult<T>` compartido
    - _Requisitos: 5.1_

  - [ ] 1.2 Implementar migraciones y esquema SQL
    - Crear `src/database/migrations.ts` con la función `runMigrations(db)` que ejecuta el DDL completo: tablas `categories`, `services`, `slots`, `appointments`, `salon_config`, `unavailable_days`
    - Incluir índices en `slots(service_id, date)` y `appointments(slot_id)`
    - _Requisitos: 5.1, 6.1_

  - [ ] 1.3 Implementar datos semilla (seed)
    - Crear `src/database/seed.ts` con la función `seedDatabase(db)` que inserta las 2 categorías, los 8 servicios de "Uñas Manos" y los 2 de "Uñas Pies", y la configuración del salón (días laborables lun-sáb, horario 09:00-18:00, duración de slot 60 min)
    - La función debe ser idempotente (no duplicar datos en reinicios)
    - _Requisitos: 1.1, 1.2, 1.3, 5.2, 6.1_

  - [ ] 1.4 Implementar DatabaseService singleton
    - Crear `src/database/DatabaseService.ts` implementando `IDatabaseService`
    - Método `initialize()`: abre la DB con `expo-sqlite`, ejecuta migraciones y seed
    - Implementar todos los métodos de consulta usando `DbResult<T>` como tipo de retorno
    - _Requisitos: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ]* 1.5 Escribir tests unitarios para DatabaseService
    - Testear que `initialize()` crea las tablas correctamente
    - Testear que el seed no duplica datos en llamadas repetidas
    - Testear que `getServices()` retorna los 10 servicios esperados
    - _Requisitos: 1.1, 1.2, 1.3, 5.2_

- [ ] 2. Implementar módulos de lógica de negocio
  - [ ] 2.1 Implementar ServiceCatalog
    - Crear `src/modules/service-catalog/ServiceCatalog.ts` implementando `IServiceCatalog`
    - Métodos: `getCategories()`, `getServicesByCategory(categoryId)`, `getAllServices()`
    - Delegar a `DatabaseService` y propagar `DbResult<T>`
    - _Requisitos: 1.1, 1.2, 1.3, 1.5_

  - [ ]* 2.2 Escribir tests unitarios para ServiceCatalog
    - Testear que `getAllServices()` retorna exactamente 10 servicios
    - Testear que `getServicesByCategory` filtra correctamente por categoría
    - Testear el manejo de error cuando la DB falla
    - _Requisitos: 1.1, 1.2, 1.3, 1.5_

  - [ ] 2.3 Implementar AvailabilityEngine
    - Crear `src/modules/availability-engine/AvailabilityEngine.ts` implementando `IAvailabilityEngine`
    - `getAvailableDays(serviceId, fromDate, rangeDays)`: itera los próximos `rangeDays` días, filtra por días laborables (config DB), excluye `unavailable_days` y días sin slots libres
    - `getSlotsForDay(serviceId, date)`: retorna slots del día ordenados por `start_time`, marcando `is_available`
    - `isSlotAvailable(slotId)`: consulta el slot individual
    - Usar `date-fns` para toda la aritmética de fechas
    - _Requisitos: 2.1, 2.2, 2.3, 2.4, 2.5, 6.2, 6.3, 6.4, 6.5_

  - [ ]* 2.4 Escribir tests unitarios para AvailabilityEngine
    - Testear que días domingo (día 0) nunca aparecen en resultados
    - Testear que días en `unavailable_days` son excluidos
    - Testear que slots con `is_available = false` no aparecen en `getSlotsForDay`
    - Testear el caso de 0 días disponibles en 60 días
    - _Requisitos: 2.1, 2.3, 2.5, 6.2, 6.4, 6.5_

  - [ ] 2.5 Implementar BookingManager
    - Crear `src/modules/booking-manager/BookingManager.ts` implementando `IBookingManager`
    - `createAppointment(input)`: en una transacción SQLite, verifica que el slot sigue disponible, inserta en `appointments`, actualiza `slots.is_available = 0`; retorna `AppointmentResult`
    - `getAppointments()`: recupera citas con JOIN a `slots` y `services`, ordenadas por fecha ascendente
    - `cancelAppointment(id, force?)`: si la cita es en menos de 2 horas y `force` no es `true`, retorna `{ success: false, reason: 'late_cancel_warning' }`; si procede, actualiza status a `'cancelled'` y llama a `releaseSlot`
    - _Requisitos: 3.2, 3.3, 3.4, 4.2, 4.4, 4.5_

  - [ ]* 2.6 Escribir tests unitarios para BookingManager
    - Testear que `createAppointment` falla con `slot_taken` si el slot ya está ocupado
    - Testear que `cancelAppointment` retorna `late_cancel_warning` si la cita es en menos de 2 horas sin `force`
    - Testear que `cancelAppointment` con `force: true` procede aunque sea tardío
    - Testear que `getAppointments` retorna citas ordenadas por fecha
    - _Requisitos: 3.4, 4.4, 4.5_

  - [ ] 2.7 Implementar NotificationManager
    - Crear `src/modules/notification-manager/NotificationManager.ts` implementando `INotificationManager`
    - `requestPermissions()`: solicita permisos con `expo-notifications`
    - `scheduleReminder(appointment)`: programa notificación local 24 horas antes de la cita usando `date-fns` para calcular el trigger; retorna el `notificationId`
    - `cancelReminder(notificationId)`: cancela la notificación programada
    - _Requisitos: 3.5_

  - [ ]* 2.8 Escribir tests unitarios para NotificationManager
    - Testear que `scheduleReminder` calcula el trigger exactamente 24 horas antes
    - Testear que `cancelReminder` llama a la API de expo-notifications con el id correcto
    - _Requisitos: 3.5_

- [ ] 3. Checkpoint — Verificar capa de datos y lógica de negocio
  - Asegurarse de que todos los tests pasan. Consultar al usuario si hay dudas antes de continuar.

- [ ] 4. Implementar contexto global y hooks
  - [ ] 4.1 Implementar AppContext y AppProvider
    - Crear `src/context/AppContext.tsx` con `useReducer` para estado global: `{ services, categories, appointments, isDbReady, dbError }`
    - Acciones: `SET_SERVICES`, `SET_CATEGORIES`, `SET_APPOINTMENTS`, `SET_DB_READY`, `SET_DB_ERROR`
    - El `AppProvider` debe llamar a `DatabaseService.initialize()` al montar y despachar `SET_DB_READY` o `SET_DB_ERROR`
    - _Requisitos: 5.2, 5.5_

  - [ ] 4.2 Implementar hooks de acceso a datos
    - Crear `src/hooks/useServiceCatalog.ts`: expone `{ categories, services, loading, error, retry }` usando `ServiceCatalog`
    - Crear `src/hooks/useAvailability.ts`: expone `{ availableDays, slotsForDay, loading, error }` recibiendo `serviceId` y `selectedDate`
    - Crear `src/hooks/useBookings.ts`: expone `{ appointments, createAppointment, cancelAppointment, loading, error }` usando `BookingManager` y `NotificationManager`
    - _Requisitos: 1.5, 2.1, 3.2, 3.5, 4.2, 4.4_

  - [ ]* 4.3 Escribir tests unitarios para hooks
    - Testear que `useServiceCatalog` expone `retry` que vuelve a llamar a `ServiceCatalog.getAllServices()`
    - Testear que `useBookings.createAppointment` llama a `NotificationManager.scheduleReminder` tras éxito
    - _Requisitos: 1.5, 3.5_

- [ ] 5. Implementar pantallas de navegación principal
  - [ ] 5.1 Configurar Expo Router y layouts
    - Crear `app/_layout.tsx` con el `AppProvider` envolviendo el `<Slot />`; mostrar pantalla de error crítico si `dbError` está presente
    - Crear `app/(tabs)/_layout.tsx` con el tab navigator: tabs "Catálogo" (icono servicios) y "Mis Citas" (icono calendario)
    - Definir constantes de tema en `src/constants/theme.ts` (colores, tipografía, espaciado)
    - _Requisitos: 5.5_

  - [ ] 5.2 Implementar HomeScreen — Catálogo de Servicios
    - Crear `app/(tabs)/index.tsx`
    - Usar `SectionList` con secciones por categoría; cada ítem es un `ServiceCard` con nombre, duración y precio
    - Al tocar un servicio, navegar a `/booking/calendar` con `{ serviceId, serviceName }`
    - Mostrar estado de carga (skeleton o spinner) y estado de error con botón "Reintentar"
    - _Requisitos: 1.1, 1.2, 1.3, 1.4, 1.5_

  - [ ] 5.3 Implementar CalendarScreen — Disponibilidad
    - Crear `app/booking/calendar.tsx`
    - Recibir `serviceId` y `serviceName` por params de ruta
    - Renderizar calendario mensual: días disponibles con color primario, días sin slots o pasados en gris no interactivos
    - Al seleccionar un día disponible, mostrar lista de slots en panel inferior; slots ocupados aparecen deshabilitados
    - Si no hay disponibilidad en 60 días, mostrar mensaje informativo con sugerencia de contacto
    - _Requisitos: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ] 5.4 Implementar BookingConfirmScreen — Confirmación de Cita
    - Crear `app/booking/confirm.tsx`
    - Recibir `slotId`, `serviceId`, `date`, `time` por params de ruta
    - Mostrar resumen: nombre del servicio, fecha y hora
    - Formulario con campo "Nombre" (requerido) y "Teléfono" (opcional)
    - Al confirmar, llamar a `useBookings.createAppointment`; si `slot_taken`, mostrar alerta y navegar de regreso a `CalendarScreen`; si éxito, navegar a `/booking/success`
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 5.5 Implementar SuccessScreen
    - Crear `app/booking/success.tsx`
    - Recibir `appointmentId` por params de ruta
    - Mostrar mensaje de confirmación con detalles de la cita
    - Botón "Volver al inicio" que resetea el stack de navegación a `/`
    - _Requisitos: 3.3_

  - [ ] 5.6 Implementar MyAppointmentsScreen — Mis Citas
    - Crear `app/(tabs)/my-appointments.tsx`
    - Mostrar lista de citas ordenadas por fecha ascendente con filtros "Próximas" / "Canceladas"
    - Cada ítem muestra: nombre del servicio, fecha, hora y estado
    - Citas confirmadas tienen botón "Cancelar"
    - Al cancelar: si la cita es en menos de 2 horas, mostrar modal de advertencia con confirmación explícita; si procede, llamar a `useBookings.cancelAppointment`
    - _Requisitos: 4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ]* 5.7 Escribir tests de componentes para pantallas principales
    - Testear que `HomeScreen` renderiza las 2 categorías y los 10 servicios
    - Testear que `HomeScreen` muestra el botón "Reintentar" cuando `error` está presente
    - Testear que `MyAppointmentsScreen` muestra el modal de advertencia para cancelaciones tardías
    - _Requisitos: 1.1, 1.5, 4.5_

- [ ] 6. Checkpoint — Verificar flujo completo de navegación
  - Asegurarse de que todos los tests pasan y el flujo Catálogo → Calendario → Confirmación → Éxito funciona end-to-end en el simulador. Consultar al usuario si hay dudas.

- [ ] 7. Integración final y generación de slots
  - [ ] 7.1 Implementar generación automática de slots al inicializar la DB
    - En `src/database/seed.ts`, después de insertar servicios, generar los slots para los próximos 60 días usando la configuración del salón (lun-sáb, 09:00-18:00, duración 60 min)
    - Usar `date-fns` para iterar fechas y calcular `start_time` / `end_time` de cada slot
    - La generación debe ser idempotente (usar `INSERT OR IGNORE`)
    - _Requisitos: 5.2, 6.2, 6.3_

  - [ ] 7.2 Conectar NotificationManager al flujo de confirmación
    - En `useBookings.createAppointment`, tras recibir `{ success: true }` de `BookingManager`, llamar a `NotificationManager.scheduleReminder(appointment)` y persistir el `notification_id` en la DB mediante `DatabaseService`
    - En `useBookings.cancelAppointment`, tras cancelar exitosamente, llamar a `NotificationManager.cancelReminder(notification_id)` si existe
    - _Requisitos: 3.5, 4.4_

  - [ ] 7.3 Implementar pantalla de error crítico de DB
    - En `app/_layout.tsx`, si `dbError` está presente en el contexto, renderizar una pantalla de error a pantalla completa que bloquee la navegación y muestre el mensaje de error
    - _Requisitos: 5.5_

  - [ ]* 7.4 Escribir tests de integración del flujo de agendamiento
    - Testear el flujo completo: seed → `AvailabilityEngine.getAvailableDays` → `BookingManager.createAppointment` → verificar slot marcado como no disponible
    - Testear que cancelar una cita libera el slot (`is_available = 1`)
    - _Requisitos: 3.2, 4.4, 6.4_

- [ ] 8. Checkpoint final — Asegurarse de que todos los tests pasan
  - Ejecutar la suite completa de tests con `jest --runInBand`. Consultar al usuario si hay dudas antes de dar por finalizada la implementación.

---

## Notas

- Las tareas marcadas con `*` son opcionales y pueden omitirse para un MVP más rápido.
- Cada tarea referencia los requisitos específicos para trazabilidad.
- Los checkpoints garantizan validación incremental antes de avanzar a la siguiente fase.
- Los tests unitarios usan Jest + React Native Testing Library; los tests de integración usan una DB SQLite en memoria.
- `fast-check` queda disponible para futuras propiedades de corrección si se definen en el diseño.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "1.3"] },
    { "id": 2, "tasks": ["1.4"] },
    { "id": 3, "tasks": ["1.5", "2.1", "2.3", "2.7"] },
    { "id": 4, "tasks": ["2.2", "2.4", "2.5", "2.8"] },
    { "id": 5, "tasks": ["2.6", "4.1"] },
    { "id": 6, "tasks": ["4.2"] },
    { "id": 7, "tasks": ["4.3", "5.1"] },
    { "id": 8, "tasks": ["5.2", "5.3"] },
    { "id": 9, "tasks": ["5.4", "5.6"] },
    { "id": 10, "tasks": ["5.5", "5.7"] },
    { "id": 11, "tasks": ["7.1", "7.2", "7.3"] },
    { "id": 12, "tasks": ["7.4"] }
  ]
}
```
