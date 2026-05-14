# Documento de Requisitos

## Introducción

Aplicación móvil para un salón de uñas desarrollada con Expo React Native y base de datos local SQLite. La app permite a los clientes explorar el catálogo de servicios disponibles, consultar la disponibilidad en un calendario y agendar citas de forma autónoma. El flujo principal es: selección de servicio → calendario de disponibilidad → selección de día y hora → confirmación de cita.

## Glosario

- **App**: La aplicación móvil del salón de uñas.
- **Cliente**: Usuario final que utiliza la App para agendar citas.
- **Cita**: Reserva de un servicio en una fecha y hora específica.
- **Servicio**: Tratamiento de uñas ofrecido por el salón (manos o pies).
- **Categoría**: Agrupación de servicios (Uñas Manos / Uñas Pies).
- **Calendario**: Vista que muestra los días disponibles para agendar.
- **Slot**: Franja horaria disponible dentro de un día para agendar una cita.
- **DB**: Base de datos local SQLite embebida en el dispositivo.
- **Booking_Manager**: Módulo encargado de gestionar la lógica de creación, consulta y cancelación de citas.
- **Service_Catalog**: Módulo que expone el catálogo de servicios y categorías.
- **Availability_Engine**: Módulo que calcula los slots disponibles para un servicio y fecha dados.
- **Notification_Manager**: Módulo encargado de enviar recordatorios locales al Cliente.

---

## Requisitos

### Requisito 1: Catálogo de Servicios

**User Story:** Como Cliente, quiero ver todos los servicios disponibles organizados por categoría, para poder elegir el tratamiento que deseo.

#### Criterios de Aceptación

1. THE Service_Catalog SHALL mostrar los servicios agrupados en dos categorías: "Uñas Manos" y "Uñas Pies".
2. THE Service_Catalog SHALL incluir los siguientes servicios en la categoría "Uñas Manos": Manos Tradicional, Semi-permanente, Jelly Tips, Sistema de uñas acrílicas, Sistema en resina, Sistema Poly Gel, Mantenimiento de sistema, Retiro y Garantía.
3. THE Service_Catalog SHALL incluir los siguientes servicios en la categoría "Uñas Pies": Pies Tradicional y Pies Semi-permanente.
4. WHEN el Cliente selecciona un servicio, THE App SHALL navegar a la pantalla de disponibilidad del calendario para ese servicio.
5. IF el Service_Catalog no puede cargar los datos desde la DB, THEN THE App SHALL mostrar un mensaje de error descriptivo y ofrecer la opción de reintentar.

---

### Requisito 2: Visualización de Disponibilidad en Calendario

**User Story:** Como Cliente, quiero ver un calendario con los días disponibles para el servicio elegido, para poder planificar mi visita.

#### Criterios de Aceptación

1. WHEN el Cliente selecciona un servicio, THE Availability_Engine SHALL calcular y mostrar los días disponibles en el calendario para los próximos 60 días.
2. WHILE el calendario está visible, THE App SHALL resaltar visualmente los días que tienen al menos un Slot disponible.
3. WHILE el calendario está visible, THE App SHALL deshabilitar visualmente los días sin Slots disponibles y los días anteriores a la fecha actual.
4. WHEN el Cliente selecciona un día disponible, THE Availability_Engine SHALL mostrar la lista de Slots horarios disponibles para ese día y servicio.
5. IF no existen Slots disponibles en los próximos 60 días para el servicio seleccionado, THEN THE App SHALL mostrar un mensaje indicando que no hay disponibilidad y sugerir al Cliente contactar al salón.

---

### Requisito 3: Selección de Horario y Confirmación de Cita

**User Story:** Como Cliente, quiero seleccionar un horario específico y confirmar mi cita, para asegurar mi lugar en el salón.

#### Criterios de Aceptación

1. WHEN el Cliente selecciona un Slot disponible, THE App SHALL mostrar un resumen de la cita con: nombre del servicio, fecha y hora seleccionadas.
2. WHEN el Cliente confirma la cita, THE Booking_Manager SHALL registrar la Cita en la DB con estado "confirmada".
3. WHEN el Booking_Manager registra una Cita exitosamente, THE App SHALL navegar a una pantalla de confirmación mostrando los detalles de la Cita.
4. IF el Slot seleccionado ya no está disponible al momento de confirmar, THEN THE Booking_Manager SHALL rechazar la operación y THE App SHALL notificar al Cliente que el horario fue tomado y mostrar los Slots disponibles actualizados.
5. WHEN el Booking_Manager registra una Cita exitosamente, THE Notification_Manager SHALL programar una notificación local de recordatorio 24 horas antes de la Cita.

---

### Requisito 4: Gestión de Citas del Cliente

**User Story:** Como Cliente, quiero consultar y cancelar mis citas agendadas, para tener control sobre mi agenda.

#### Criterios de Aceptación

1. THE App SHALL proveer una sección "Mis Citas" donde el Cliente pueda ver todas sus Citas con estado "confirmada" y "cancelada".
2. WHEN el Cliente accede a "Mis Citas", THE Booking_Manager SHALL recuperar todas las Citas del Cliente desde la DB ordenadas por fecha ascendente.
3. WHEN el Cliente selecciona una Cita con estado "confirmada", THE App SHALL mostrar la opción de cancelar la Cita.
4. WHEN el Cliente confirma la cancelación de una Cita, THE Booking_Manager SHALL actualizar el estado de la Cita a "cancelada" en la DB y THE Availability_Engine SHALL liberar el Slot correspondiente.
5. IF la Cita a cancelar tiene una fecha de inicio en menos de 2 horas, THEN THE App SHALL mostrar una advertencia indicando que la cancelación tardía puede estar sujeta a políticas del salón, y requerir confirmación explícita del Cliente.

---

### Requisito 5: Persistencia Local con SQLite

**User Story:** Como Cliente, quiero que mis citas y datos estén disponibles sin conexión a internet, para poder usar la app en cualquier momento.

#### Criterios de Aceptación

1. THE DB SHALL almacenar el esquema de tablas necesario para: servicios, slots de disponibilidad, y citas.
2. WHEN la App se inicia por primera vez, THE DB SHALL inicializarse con el catálogo de servicios predefinido y los slots de disponibilidad configurados.
3. THE Booking_Manager SHALL realizar todas las operaciones de lectura y escritura de Citas exclusivamente sobre la DB local sin requerir conexión a internet.
4. WHEN la App se inicia en ejecuciones posteriores a la primera, THE DB SHALL preservar todos los datos de Citas previamente registrados.
5. IF la inicialización de la DB falla al iniciar la App, THEN THE App SHALL mostrar un mensaje de error crítico e impedir el uso de la funcionalidad de agendamiento hasta que la DB esté disponible.

---

### Requisito 6: Configuración de Disponibilidad (Administración)

**User Story:** Como administrador del salón, quiero configurar los horarios y días de atención disponibles, para que los clientes solo puedan agendar en los horarios reales del salón.

#### Criterios de Aceptación

1. THE DB SHALL almacenar la configuración de días laborables (lunes a sábado) y el rango de horario de atención del salón.
2. THE Availability_Engine SHALL generar Slots únicamente dentro de los días laborables y el rango horario configurado en la DB.
3. WHERE la configuración de duración de Slot está definida, THE Availability_Engine SHALL dividir el rango horario en Slots de la duración configurada (por defecto 60 minutos).
4. WHEN un Slot es ocupado por una Cita confirmada, THE Availability_Engine SHALL excluir ese Slot de los resultados de disponibilidad para ese servicio, fecha y hora.
5. THE DB SHALL permitir marcar días específicos como no disponibles (feriados o días de cierre) para que THE Availability_Engine los excluya del calendario.
