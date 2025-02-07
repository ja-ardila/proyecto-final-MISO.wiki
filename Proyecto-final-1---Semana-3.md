
## **1. Requisitos de Calidad**

### **1.1 Atributos de Calidad**

Atributo | Descripción
---|---
Seguridad|Es la capacidad del sistema para resistir ataques, prevenir accesos no autorizados y proteger la integridad de los datos y operaciones. 
Integración|Es la capacidad del sistema para interactuar con otros sistemas internos o externos de manera fluida y eficiente.
Confidencialidad|Garantiza que solo las personas o sistemas autorizados puedan acceder a información sensible.
Disponibilidad|Es la capacidad del sistema para estar operativo y accesible cuando los usuarios lo necesitan, minimizando tiempos de inactividad y asegurando la continuidad del servicio.
Escalabilidad|Es la capacidad del sistema para manejar un aumento en la carga de trabajo sin degradar el rendimiento.
Latencia|Es el tiempo que tarda el sistema en responder a una solicitud del usuario.

### **1.2 Escenarios de Calidad**

#### ***1.2.1 Seguridad***

ID | Seguridad #001 | | |
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario de aplicación web o móvil | Se realiza una transacción en el sistema | Sistema| En operación normal
Respuesta | Medida de la respuesta ||
La transacción deben estar cifradas con **TLS 1.2 o superior**  | El 100% de las transacciones ||

ID | Seguridad #002 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario que no debe tener acceso al sistema | Se realiza intento de ingreso al sistema | Sistema| En operación normal 
Respuesta | Medida de la respuesta ||
Impedir ingreso y autorización de usuario que no se pueda **autenticar mediante OAuth 2.0** | El 100% de los intentos de ingreso ||

ID | Seguridad #003|||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario de aplicación web o móvil | Se realiza ingreso y/o operaciones en el sistema | Sistema| En operación normal 
Respuesta | Medida de la respuesta ||
Se debe registrar log de auditoría | El 100% de los ingresos y peticiones ||

#### **1.2.2 Integración**

- El sistema debe permitir la integración del módulo de compras con los módulos de inventario y ventas en **menos de 2 segundos**.

ID | Integración #001 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario de la aplicación web o móvil | Se realiza compra con base en los productos que hay e inventario y con base en las ventas realizadas | Sistema| En operación normal
Respuesta | Medida de la respuesta ||
Se pueden ver los productos en inventario y los productos vendidos para poder realizar una nueva compra | **Menos de 2 segundos**. ||

ID | Integración #002 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario app web o móvil | Ir a la sección de la app en donde se puede ver la información del inventario | Sistema | En operación normal
Respuesta | Medida de la respuesta ||
Ver la información en tiempo real del inventario | **Menos de 2 segundos**||

#### **1.2.3 Confidencialidad**
- Los datos de clientes y proveedores deben estar cifrados en reposo y en tránsito.

- Solo usuarios con permisos específicos podrán acceder a información sensible.

ID | Confidencialidad #001 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario sin permisos necesarios | Intento de ingreso a información sensible | Sistema | En operación normal
Respuesta | Medida de la respuesta ||
Impedimento para poder acceder a esta información sensible | **100% de las veces** ||

- Implementación de enmascaramiento de datos en consultas que contengan información sensible.

ID | Confidencialidad #002 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario | Realizar búsqueda que tenga información sensible | Sistema | En operación normal
Respuesta | Medida de la respuesta ||
La información brindada cuenta con enmascaramiento de datos | **100% de las veces** ||

#### **1.2.4 Disponibilidad**

- El sistema debe estar disponible **99.9% del tiempo (7x24x365)**.

ID | Disponibilidad #001 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario | Utilizar el sistema | Sistema | En operación normal
Respuesta | Medida de la respuesta ||
Sistema operativo y disponible | **99.9% del tiempo (7x24x365)** ||

- La infraestructura debe contar con redundancia para evitar caídas del servicio.

ID | Disponibilidad #002 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Usuario | Utilizar el sistema cuando se produjo una caída del servicio | Sistema | En operación normal
Respuesta | Medida de la respuesta ||
Sistema disponible gracias a redundancia | **99.9% del tiempo** ||

- Se deben implementar mecanismos de recuperación ante fallos con un **RTO (Recovery Time Objective) menor a 5 minutos**.

#### **1.2.5 Escalabilidad**
- El sistema debe manejar **mínimo 100 pedidos por minuto** y escalar hasta **400 pedidos por minuto en picos de demanda**.

ID | Escalabilidad #001 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente |
Vendedor o Cliente | Se reciben pedidos a procesar |Sistema | En alta demanda
Respuesta | Medida de la respuesta ||
El sistema procesa los pedidos | Debe manejar mínimo 100 pedidos por minuto en condiciones normales y escalar hasta 400 pedidos por minuto en picos de demanda ||

- Debe soportar un incremento del **30% en el número de usuarios simultáneos** sin afectar el rendimiento.

ID | Escalabilidad #002 |||
-- | -- | -- | -- |
Fuente | Estímulo |Artefacto|Ambiente
Usuario | El usuario opera el sistema |Sistema | En alta demanda
Respuesta | Medida de la respuesta ||
El sistema soporta el incremento de usuarios sin afectar el rendimiento | Debe mantener un tiempo de respuesta de 2 segundos o menos para operaciones críticas con un incremento del 30% en usuarios simultáneos. ||

#### **1.2.6 Latencia**
- El tiempo de registro de un cliente debe ser menor a **1 segundo**.

ID | Latencia #001 |||
-- | -- | -- | -- |
Fuente | Estímulo | Artefacto | Ambiente
Un usuario final | Se realiza registro de un nuevo cliente |Sistema | En operación normal
Respuesta | Medida de la respuesta ||
El sistema procesa y almacena la información del cliente correctamente  | En menos de **1 segundo**. ||

- La consulta de pedidos debe ejecutarse en menos de **2 segundos**.

ID | Latencia #002 |||
-- | -- | -- | -- |
Fuente | Estímulo|Artefacto| Ambiente
Un usuario final | Se realiza la consulta de pedidos en la plataforma|Sistema| En operación normal
Respuesta | Medida de la respuesta||
El sistema recupera y muestra la información de los pedidos correctamente | El tiempo de respuesta no debe superar 2 segundos ||

- El cálculo de rutas de entrega debe completarse en **menos de 5 segundos**.

ID | Latencia #003 |||
-- | -- | -- | -- |
Fuente | Estímulo |Artefacto| Ambiente
Encargados de logística | Se solicita el cálculo de la mejor ruta de entrega para un pedido|Sistema| En operación normal
Respuesta | Medida de la respuesta ||
El sistema procesa la solicitud y devuelve la mejor ruta de entrega | El cálculo debe completarse en menos de **5 segundos**||

- El algoritmo de cálculo para la optimización de compras debe generar su resultado en **menos de 4 segundos**.

ID | Latencia #004 |||
-- | --| -- | -- |
Fuente | Estímulo |Artefacto| Ambiente
Área de compras | Se solicita el cálculo para optimizar las compras de productos|Sistema| En operación normal
Respuesta | Medida de la respuesta ||
El sistema procesa la solicitud y genera el plan de compra óptimo | El cálculo debe completarse en menos de **4 segundos**||