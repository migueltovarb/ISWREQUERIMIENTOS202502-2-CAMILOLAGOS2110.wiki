# 1. Introducción
## 1.1 Propósito

Este documento describe los requisitos del sistema de reservas de hotel “HotelEase”, versión 1.0. Su propósito es definir de manera detallada las funcionalidades, restricciones y características del sistema, cuyo objetivo principal es permitir a los usuarios realizar reservas de habitaciones en línea, gestionar la disponibilidad y optimizar los procesos administrativos del personal del hotel. Este SRS cubre todos los aspectos del sistema a desarrollar.

## 1.2 Convenciones del Documento

* El presente documento adopta las siguientes convenciones:

* Los requisitos funcionales se identifican con el prefijo RQ_###.

* Los requisitos no funcionales se identifican con el prefijo RQNF_###.

* El uso de palabras clave sigue esta semántica:
  * Debe: requisito obligatorio.
  * Debería: requisito recomendado, pero no esencial.
  * Puede: requisito opcional.

## 1.3 Audiencia Prevista y Sugerencias de Lectura

* Este documento está dirigido a:

* Desarrolladores del sistema.

* Personal encargado de pruebas (testers).

* Administradores y personal operativo del hotel.

* Clientes o partes interesadas clave.

Se recomienda que los lectores se centren en las secciones relevantes a su rol: los desarrolladores en los requisitos funcionales y de diseño, los testers en los casos de uso y criterios de aceptación, y el personal administrativo en los procesos de gestión del sistema.

## 1.4 Alcance del Producto

El HotelEase permitirá a los clientes buscar habitaciones disponibles, realizar, modificar o cancelar reservas en línea. Además, proporcionará al personal del hotel herramientas para gestionar habitaciones, consultar el historial de reservas y generar reportes administrativos. El sistema busca mejorar la eficiencia operativa y ofrecer una experiencia de usuario ágil y confiable.

### 1. Gestión de Usuarios

* RQ_001: El sistema debe permitir el registro, inicio y cierre de sesión de usuarios (clientes y personal del hotel).
* RQ_002: El sistema debe manejar los roles de usuario: administrador, recepcionista, gerente, personal de limpieza y cliente.
* RQ_003: El sistema debe permitir al administrador crear, editar, eliminar y asignar permisos a los usuarios del personal.
* RQ_004: El sistema debe permitir la recuperación de contraseña mediante correo electrónico o número de teléfono.

### 2. Gestión de Reservas

* RQ_005: El sistema debe permitir a los clientes buscar habitaciones disponibles según fechas, tipo de habitación y sede.
* RQ_006: El sistema debe permitir realizar reservas en línea, seleccionando tipo de habitación, fechas y medio de pago.
* RQ_007: El cliente debe poder modificar o cancelar sus reservas dentro del plazo establecido por las políticas del hotel.
* RQ_008: El sistema debe enviar confirmaciones automáticas de reserva, modificación o cancelación vía correo electrónico y WhatsApp.
* RQ_009: El sistema debe manejar tarifas variables por temporada alta, baja y feriados nacionales.
* RQ_010: El sistema debe aplicar tarifas diferenciadas para huéspedes nacionales y extranjeros.

### 3. Gestión de Habitaciones y Sedes

* RQ_011: El sistema debe permitir administrar las tres sedes del hotel desde una misma plataforma centralizada.
* RQ_012: El sistema debe permitir gestionar habitaciones clasificadas en tipos: individual, doble, familiar y suite.
* RQ_013: El sistema debe registrar los servicios incluidos por tipo de habitación (TV, WiFi, desayuno, minibar, etc.).
* RQ_014: El personal autorizado debe poder agregar, editar o desactivar habitaciones según mantenimiento o disponibilidad

### 4. Gestión de Huéspedes

* RQ_015: El sistema debe registrar los datos de cada huésped: nombre completo, documento o pasaporte, nacionalidad, correo, teléfono, fecha de nacimiento, dirección y medio de pago.
* RQ_016: El sistema debe mantener un historial de reservas por huésped, incluyendo fechas, habitación y pagos realizados.
* RQ_017: El sistema debe generar estadísticas de huéspedes frecuentes y su comportamiento de reserva.

### 5. Pagos y Facturación

* RQ_018: El sistema debe permitir pagos en efectivo, datáfono, transferencias, PSE, Nequi, Daviplata y tarjetas de crédito/débito.
* RQ_019: El sistema debe emitir facturas electrónicas de acuerdo con la normativa vigente.
* RQ_020: El sistema debe registrar la información de cada transacción para fines contables y de auditoría.

### 6. Integraciones Externas

* RQ_021: El sistema debe integrarse con el Registro Nacional de Turismo para cumplir con la normativa del sector.
* RQ_022: El sistema debe sincronizar disponibilidad y reservas con plataformas externas como Booking, Airbnb y Expedia.

### 7. Inventario y Servicios

* RQ_023: El sistema debe incluir un módulo de control de inventario para toallas, sábanas, minibar y productos de aseo.
* RQ_024: El sistema debe generar alertas automáticas de bajo inventario y permitir registrar entradas y salidas de productos.

### 8. Reportes y Estadísticas

* RQ_025: El sistema debe generar reportes automáticos de ocupación, ingresos y reservas canceladas, filtrados por fechas y sede.
* RQ_026: El sistema debe permitir exportar reportes en formatos PDF y Excel.
* RQ_027: El sistema debe generar gráficos estadísticos sobre reservas, ocupación por tipo de habitación y comportamiento del cliente.

### 9. Operación y Conectividad

* RQ_028: El sistema debe funcionar principalmente en línea, pero contar con un modo offline básico para registrar ingresos y salidas en caso de pérdida de conexión.

## 1.5 References
* IEEE 830-1998 SRS Standard
* Manual de operaciones del hotel (versión interna)