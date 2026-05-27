# Sistema de Turnos

## Descripción General del Sistema
El sistema de gestión de turnos deja que los clientes reserven, consulten y cancelen citas, mientras los recepcionistas se ocupan de atender y finalizar el servicio. Los turnos aparecen en la Pantalla/TV a través de notificaciones en tiempo real, y un sistema externo puede sincronizar datos. La arquitectura se organiza en capas: cliente, servidor de aplicación con GestorTurnos (que es un Singleton), base de datos PostgreSQL, servidor de notificaciones en Node.js y pantallas conectadas por WebSocket. Se utilizan patrones de diseño como Singleton, Prototype, Bridge y Adapter, lo que asegura que el sistema sea modular, escalable y flexible.

## Diagrama de caso de uso
<img width="921" height="943" alt="image" src="https://github.com/user-attachments/assets/4a09341c-b384-4009-b66c-7e8926a06801" />

El describe el funcionamiento del Sistema de Gestión de Turnos Digitales (Tunomático), cuyo objetivo es automatizar la recepción y atención de clientes, diferenciando entre turnos generales y turnos prioritarios para adultos mayores, conforme a la normativa vigente.
El sistema administra en tiempo real la asignación de turnos, la gestión de la sala de espera y la notificación de llamados, asegurando un flujo ordenado y eficiente.

En el modelo intervienen cuatro actores principales:
- **Cliente**: reserva, consulta o cancela turnos mediante autoservicio.  
- **Recepcionista**: llama, atiende y finaliza turnos.  
- **Sistema Externo**: sincroniza datos y mantiene la información actualizada.  
- **Pantalla/TV**: muestra y notifica los turnos en la sala de espera.

## Diagrama de clase
<img width="993" height="825" alt="image" src="https://github.com/user-attachments/assets/8676d361-1d68-4e1d-8844-005c679cad27" />

**Cliente**:
Su rol es representar al usuario del sistema que solicita un turno. Atributos: rut, nombre, teléfono, esPrioritario. Métodos: reservarTurno, consultarEstadoTurno, cancelarTurno, ingresarRut, seleccionarTipo. Relaciones: Se asocia con SolicitudReserva (1 Cliente genera 0..* Solicitudes). Interactúa con GestorTurnos para reservar/cancelar.

**Recepcionista**:
Su rol es gestionar la atención en ventanilla. Atributos: id, nombre, ventanilla. Métodos: llamarAtenderSiguiente, finalizarTurno, consultarTurnosFaltantes, getTurnoActual. Relaciones: Atiende Turnos (1 Recepcionista -> 0..* Turnos). Se comunica con GestorTurnos para obtener y finalizar turnos.

**SolicitudReserva**:
Su rol es actuar como objeto de transferencia de datos (DTO) que captura la petición del cliente antes de procesar el turno. Atributos: rut, tipoAtencion, esPrioritario, fechaHora. Métodos: validar, toString. Relaciones: Es generada por el Cliente y procesada por el GestorTurnos.

**GestorTurnos (Singleton)**:
Su rol es administrar la cola de turnos y controlar la lógica central. Atributos: instancia, turnosEspera, turnoActual, contadorNormal, contadorPrioritario, rachaPrioritariosAtendidos. Métodos: getInstance, reservarTurno, llamarSiguiente, cancelarTurno, getTurnoActual, getTurnosFaltantes. Relaciones: Controla 0..* Turnos. Se conecta con Cliente y Recepcionista. Se integra con SistemaExternoAdapter.

**Turno (Prototype)**:
Su rol es representar la cita o turno. Atributos: id, numero, rut, tipoAtencion, estado, fechaHora, esPrioritario. Métodos: clone, getNumero, setEstado, getRut, getTipoAtencion. Relaciones: Es controlado por GestorTurnos y generado mediante el sistema de servicios. Se especializa en TurnoNormal y TurnoPrioritario.

**TurnoNormal**:
Subclase de Turno. Atributos: prioridad = 0, prefijo = "N". Métodos: asignarNumero, getPrioridad.

**TurnoPrioritario**:
Subclase de Turno. Atributos: motivoPrioridad, prioridad = 1, prefijo = "P". Métodos: asignarNumero, getMotivo, setPrioridad.

**Servicio (Abstract)**:
Su rol es definir la estructura para generar los turnos según la categoría de atención. Atributos: nombre. Métodos: generarTurno. Subclases: ServicioRegular (instancia y configura TurnoNormal) y ServicioPrioritario (instancia y configura TurnoPrioritario). Relaciones: Genera 0..* Turnos de manera estructurada.

**Notificación (Bridge)**:
Su rol es manejar la abstracción de la comunicación hacia clientes o dispositivos. Atributos: implementor, turno, mensaje. Métodos: notificar, setImplementor, getDetalle, cancelarNotificacion. Relaciones: 1 Notificación -> 1 Turno. Delega la acción concreta en la interfaz INotificador.

**INotificador / PantallaTVNotificador / SmsNotificador**:
Representan la implementación del canal de avisos del patrón Bridge. `INotificador` define los métodos `notificar`, `mostrarTurno` y `enviarAlerta`. 
- `PantallaTVNotificador` maneja los atributos `canal` y `resolución` para enviar los datos hacia el monitor físico de la sala.
- `SmsNotificador` maneja `telefono` y `apiKey` para alertas móviles.

**PantallaTV**:
Su rol es el componente físico/hardware en el monitor de la sala de espera que rinde las alertas visuales. Atributos: id, ubicación, resolución. Métodos: mostrarTurno, notificarTurno, limpiarPantalla. Relaciones: Se conecta con PantallaTVNotificador para recibir las actualizaciones en tiempo real.

**SistemaExternoAdapter / ISistemaExterno / SistemaExternoReal**:
Su rol es integrar el sistema con plataformas externas mediante el patrón Adapter. El `SistemaExternoAdapter` se conecta con el `GestorTurnos` y traduce los métodos de la interfaz `ISistemaExterno`, implementada físicamente por `SistemaExternoReal` (que maneja urlBase, token y timeout).

**Enumeraciones**:
- **TipoAtencion**: GENERAL, CAJA, INFORMACION, TRAMITE, RECLAMO, OTRO.
- **EstadoTurno**: PENDIENTE, EN_ATENCION, FINALIZADO, CANCELADO, AUSENTE.

## Diagrama de Implementación
<img width="1054" height="291" alt="image" src="https://github.com/user-attachments/assets/f04246f0-c49f-49c0-b3c6-b9e57a210873" />

## Decisiones Técnicas
- **Arquitectura por capas:** Separé el sistema en cliente, servidor, base de datos, notificaciones y sistema externo para que cada parte tenga su función clara.
- **Spring Boot en el servidor:** Usé Spring Boot porque facilita crear APIs REST y manejar la lógica de turnos.
- **Base de datos PostgreSQL:** Elegí PostgreSQL para guardar solicitudes, servicios y turnos porque es confiable y soporta transacciones.
- **GestorTurnos como Singleton:** Lo definí como Singleton para que exista una sola instancia en memoria y todos accedan al mismo gestor, garantizando una única cola global sin duplicados.
- **Prototype para turnos:** Decidí usar Prototype para generar y clonar turnos normales o prioritarios de forma rápida basándose en plantillas preconfiguradas.
- **Bridge en notificaciones:** Implementé Bridge para que Notificación delegue en Notificador y así poder cambiar la forma de notificar sin modificar la abstracción.
- **Adapter para sistemas externos:** Usé Adapter para traducir el contrato de sistemas externos y que el GestorTurnos no dependa directamente de ellos.
- **Comunicación REST y WebSocket:** Los clientes y recepcionistas se conectan al servidor por REST, y las pantallas de sala reciben notificaciones en tiempo real por WebSocket hacia el componente PantallaTV.
- **Servidor de notificaciones con Node.js:** Separé las notificaciones en Node.js porque es ligero y eficiente para manejar tiempo real.

## Reflexión Final del Modelado
La modelación del sistema de turnos permitió dejar en claro su lógica, así como la arquitectura. Se vieron los actores involucrados, los casos de uso y los componentes técnicos con suma claridad. Singleton, Prototype, Bridge y Adapter como patrones aplicados aseguraron mucha modularidad y flexibilidad además. Por otro lado, dividirlo en capas (cliente, servidor, base de datos, notificaciones, sistema externo) mantuvo el orden y la mantenibilidad. Para finalizar, se logró un diseño en el modelado que fue coherente, escalable y listo para crecer, objetivos de claridad y eficiencia cumpliendo plenamente.
