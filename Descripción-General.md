# 2. Overall Description
## 2.1 Product Perspective
El sistema de reservas de hotel es un producto diseñado para mejorar la eficiencia del proceso de reservas tanto para clientes como para el personal del hotel. Se integrará con el sistema de gestión del hotel existente (por ejemplo, facturación o control de habitaciones), pero funcionará principalmente como una solución autónoma basada en web y dispositivos móviles.
Este sistema incluirá:
* Módulo de clientes (público externo).
* Módulo de administración (uso interno).
* Integración con base de datos central del hotel.

Diagrama de contexto:


## 2.2 Product Functions
A nivel general, el sistema proporcionará las siguientes funciones:
* Registro y autenticación de usuarios
* Búsqueda de habitaciones por fechas, tipo y capacidad
* Visualización de detalles de habitaciones y tarifas
* Realización, modificación y cancelación de reservas
* Envío automático de confirmaciones por correo electrónico
* Gestión de disponibilidad de habitaciones
* Administración de usuarios, habitaciones, precios y reservas
* Generación de reportes estadísticos y financieros

![Diagrama drawio](https://github.com/user-attachments/assets/887a0084-49c0-4a01-aedb-211d5d09b742)

## 2.3 User Classes and Characteristics
| Clases de Usuarios | Descripción |
|------------------|-----------|
| Cliente | Usuario general que realiza reservas. Necesita una interfaz sencilla e intuitiva. |
| Recepcionista | Gestiona reservas, atención a clientes. Tiene acceso a funciones operativas. |
| Administrador del Sistema | Accede a la configuración general, reportes y gestión de usuarios. |
| Mantenimiento y Limpieza | Puede ver el estado de habitaciones asignadas, sin acceso a datos sensibles. |

## 2.4 Operating Environment
* Plataforma web accesible desde navegadores modernos (Chrome, Firefox, Safari)
* Lenguajes de desarrollo: Python/Django, HTML

## 2.5 Design and Implementation Constraints
* Uso obligatorio de HTTPS para todas las comunicaciones
* Cumplimiento con la Ley de Protección de Datos Personales
* Debe integrarse con el sistema contable del hotel
* El sistema debe estar disponible 24/7 con tolerancia a fallos

## 2.6 User Documentation
