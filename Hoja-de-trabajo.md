## Hoja de trabajo con objetivos, restricciones y requisitos de calidad


## **1. Objetivos**
### **1.1 Optimización del proceso de compras**


Descripción | Implementar un módulo de compras que permita gestionar proveedores, productos y pedidos de manera eficiente.
---|---
Tiempo de cumplimiento | 16 semanas después de comenzar el proyecto (cuando se haga entrega del proyecto)
Mejora esperada del negocio | Se busca mejorar la compra de productos que ofrece CCP, facilitando esta labor y reduciendo errores.
Cómo puede afectar la arquitectura | Se debe tener en cuenta las regulaciones de cada país a la hora de implementar este módulo ya que cada proveedor se encontrará en un país distinto, lo que puede complicar las operaciones de adquisición de productos. También se debe tener en cuenta la divisa que cada país tendrá.

Descripción | Reducir los costos asociados a errores en la entrega de pedidos en un 10%
---|---
Tiempo de cumplimiento | En los próximos 2 años
Mejora esperada del negocio | Los errores en la entrega de pedidos le cuestan a CCP USD 800,000 anuales **Reducir estos costos en un 10%** equivaldrá a USD 80,000 anuales, mejorando la satisfacción del cliente y la eficiencia operativa.
Cómo puede afectar la arquitectura | Existirá un mayor número de usuarios en simultáneo, por lo tanto, el sistema debe ser adaptable a situaciones de alta demanda. Las locaciones geográficas aumentarán la dificultad de despliegue. Además, el rendimiento de la solución puede disminuir si se introduce latencia por la locación. Las regulaciones legales respecto del manejo de información pueden variar en cada país o zona geográfica, estas deben ser tenidas en cuenta. El atributo de seguridad puede verse afectado debido a los estándares y/o regulaciones de seguridad locales.

### **1.2 Automatización y control de inventarios**

Descripción | Implementar un sistema que registre el ingreso y salida de productos en bodegas en tiempo real.
---|---
Tiempo de cumplimiento | Apenas se entregue el proyecto (16 semanas)
Mejora esperada del negocio | Tener un sistema que en tiempo real te diga el inventario de CCP mejoraría la capacidad de respuesta de la empresa frente a sus clientes, dando información certera frente a la disponibilidad de los productos. Esta información debe estar actualizada en **menos de 2 segundos**.
Cómo puede afectar la arquitectura | Si es utilizada por 30 bodegas en 5 países diferentes se debe considerar tener una latencia muy baja teniendo en cuenta las capacidades de computación de los servidores que se utilicen. Tener en cuenta usuarios simultáneos utilizando este sistema y proyectar una escalabilidad para un eventual crecimiento de bodegas y países de CCP.

Descripción | Reducir las pérdidas por productos perecederos en un 60%
---|---
Tiempo de cumplimiento | 1 año
Mejora esperada del negocio | Las pérdidas actuales por productos perecederos ascienden a USD 450,000 **Reducir estos costos en un 60%** equivaldrá a USD 270,000 anuales, mejorando la rentabilidad y la eficiencia operativa.
Cómo puede afectar la arquitectura | El sistema debe incluir un módulo de gestión de inventarios que permita monitorear en tiempo real el estado de los productos perecederos (fechas de vencimiento, cadena de frío, etc.). Debe implementarse un algoritmo que optimice las compras de productos perecederos, basado en la rotación de inventarios y la demanda proyectada.

### **1.3 Mejoras en la fuerza de ventas**
- Dotar a los vendedores de una app móvil que les permita registrar pedidos en línea, consultar inventarios en tiempo real y optimizar rutas de visita.  
- Asegurar la disponibilidad del sistema en un **99.9% (7x24x365).**  

### **1.4 Optimización de la logística y entregas**
- Implementar una aplicación web para la gestión de entregas y rutas.

Descripción | Optimizar la generación de rutas de entrega **en menos de 5 segundos**.
---|---
Tiempo de cumplimiento | Apenas se entregue el proyecto (16 semanas)
Mejora esperada del negocio | Se espera aumentar la satisfacción de los clientes al poder entregar los pedidos más rápido.
Cómo puede afectar la arquitectura | Se debe generar la herramienta de forma que cumpla con el requisito de velocidad. Este sistema debe adaptarse a poder tener muchas rutas en los diferentes países, por lo que se tiene que tener en cuenta la capacidad inicial y la capacidad de rutas que se pueden tener a futuro.

### **1.5 Mejorar la experiencia del cliente**
- Proveer una app móvil para clientes que permita la consulta y gestión de pedidos de forma autónoma.

Descripción | Asegurar que **el tiempo de registro de un cliente sea menor a 1 segundo** y la consulta de pedidos menor a 2 segundos.
---|---
Tiempo de cumplimiento | Apenas se entregue el proyecto (16 semanas)
Mejora esperada del negocio | Queremos aumentar la satisfacción de los clientes frente a la empresa CCP, para esto debemos tener en cuenta que su tiempo es muy valioso y por esto mismo **el tiempo de registro de un cliente debe ser menor a 1 segundo** y **el tiempo de consulta de un pedido debe ser menor a 2 segundos**. La satisfacción de los clientes se verá reflejada en más ventas para CCP.
Cómo puede afectar la arquitectura | El sistema debe adaptarse a situaciones de alta demanda de clientes y debe tener la capacidad suficiente para poder cumplir con los tiempos demandados.

---

## **2. Restricciones de Negocio**
1. **Tiempo de entrega del prototipo:**  
   - **16 semanas** para diseñar y desarrollar una versión funcional del sistema.  
2. **Capacidad del equipo:**  
   - **Máximo 4 personas en planeación, diseño y arquitectura** durante las primeras 8 semanas.  
   - **Máximo 4 personas en desarrollo** durante las siguientes 8 semanas.  
3. **Presupuesto limitado:**  
   - Se debe priorizar funcionalidades esenciales para el prototipo. Presupuesto estimado de mano de obra $100.000.000 de pesos colombianos.
4. **Cumplimiento de normativas comerciales y tributarias:**  
   - Adaptación a las regulaciones de los 5 países donde opera CCP.  
5. **Escalabilidad del sistema:**  
   - El sistema debe soportar **mínimo 100 pedidos por minuto** con capacidad de escalar a **400 pedidos por minuto en picos de demanda.**  

---

## **3. Restricciones de Tecnología**
1. **Integración con sistemas existentes:**  
   - El sistema debe integrar los módulos de inventario, compras y ventas.  
2. **Disponibilidad y rendimiento:**  
   - **Disponibilidad 99.9%**  
   - Respuesta de consultas en menos de **2 segundos**.  
3. **Seguridad:**  
   - Autenticación mediante **OAuth 2.0** y cifrado de datos sensibles.  
4. **Escalabilidad:**  
   - La arquitectura debe permitir la escalabilidad horizontal para manejar carga variable.  
5. **Tecnologías definidas:**
   - **Backend:** Python (Flask)
   - **Base de datos:** PostgreSQL
   - **Frontend web:** Angular
   - **Aplicación móvil:** Kotlin y Java
   - **Infraestructura:** Google Cloud

---

## **4. Requisitos de Calidad**

### **4.1 Atributos de Calidad**

Atributo | Descripción
---|---
Seguridad|Es la capacidad del sistema para resistir ataques, prevenir accesos no autorizados y proteger la integridad de los datos y operaciones. 
Integración|Es la capacidad del sistema para interactuar con otros sistemas internos o externos de manera fluida y eficiente.
Confidencialidad|Garantiza que solo las personas o sistemas autorizados puedan acceder a información sensible.
Disponibilidad|Es la capacidad del sistema para estar operativo y accesible cuando los usuarios lo necesitan, minimizando tiempos de inactividad y asegurando la continuidad del servicio.
Escalabilidad|Es la capacidad del sistema para manejar un aumento en la carga de trabajo sin degradar el rendimiento.
Latencia|Es el tiempo que tarda el sistema en responder a una solicitud del usuario.
Facilidad de modificación|Es la capacidad de un sistema para ser modificado de manera eficiente y efectiva, ya sea para corregir errores, adaptarse a nuevos requisitos, mejorar su funcionalidad o realizar cambios en su configuración.

### **4.2 Escenarios de Calidad**

#### ***4.2.1 Seguridad***

ID | Seguridad #001
-- | --
Fuente | Estímulo
Usuario de aplicación web o móvil | Se realiza una transacción en el sistema
Respuesta | Medida de la respuesta
La transacción deben estar cifradas con **TLS 1.2 o superior**  | El 100% de las transacciones

ID | Seguridad #002
-- | --
Fuente | Estímulo
Usuario que no debe tener acceso al sistema | Se realiza intento de ingreso al sistema
Respuesta | Medida de la respuesta
Impedir ingreso y autorización de usuario que no se pueda **autenticar mediante OAuth 2.0** | El 100% de los intentos de ingreso

ID | Seguridad #003
-- | --
Fuente | Estímulo
Usuario de aplicación web o móvil | Se realiza ingreso y/o operaciones en el sistema
Respuesta | Medida de la respuesta
Se debe registrar log de auditoría | El 100% de los ingresos y peticiones

#### **4.2.2 Integración**

- El sistema debe permitir la integración del módulo de compras con los módulos de inventario y ventas en **menos de 2 segundos**.

ID | Integración #001
-- | --
Fuente | Estímulo
Usuario de la aplicación web o móvil | Se realiza compra con base en los productos que hay e inventario y con base en las ventas realizadas
Respuesta | Medida de la respuesta
Se pueden ver los productos en inventario y los productos vendidos para poder realizar una nueva compra | **Menos de 2 segundos**.

- La modificación de reglas tributarias y comerciales debe realizarse en **menos de 10 horas/hombre**.

ID | Integración #002
-- | --
Fuente | Estímulo
Administrador del sistema | Solicitar modificación de reglas tributarias y comerciales
Respuesta | Medida de la respuesta
Reglas tributarias y comerciales modificadas | **Menos de 10 horas/hombre**

- La información del inventario debe actualizarse en tiempo real con cada nuevo pedido o ajuste de stock.

ID | Integración #003
-- | --
Fuente | Estímulo
Usuario app web o móvil | Ir a la sección de la app en donde se puede ver la información del inventario
Respuesta | Medida de la respuesta
Ver la información en tiempo real del inventario | **Menos de 2 segundos**

- El algoritmo de cálculo para la optimización de compras debe poder ser modificado, actualizado o mejorado en **menos de 30 horas/hombre**.

ID | Integración #004
-- | --
Fuente | Estímulo
Director de compras | Programar ajuste/modificación en el algoritmo de cálculo para la optimización de compras
Respuesta | Medida de la respuesta
Algoritmo para la optimización de compras modificado | **Menos de 30 horas/hombre**

#### **4.2.3 Confidencialidad**
- Los datos de clientes y proveedores deben estar cifrados en reposo y en tránsito.

ID | Confidencialidad #001
-- | --
Fuente | Estímulo
Encargado de compras o cliente | Ingreso de datos al sistema
Respuesta | Medida de la respuesta
Datos cifrados en reposo y en tránsito | **100% de las veces**

- Solo usuarios con permisos específicos podrán acceder a información sensible.

ID | Confidencialidad #002
-- | --
Fuente | Estímulo
Usuario sin permisos necesarios | Intento de ingreso a información sensible
Respuesta | Medida de la respuesta
Impedimento para poder acceder a esta información sensible | **100% de las veces**

- Implementación de enmascaramiento de datos en consultas que contengan información sensible.

ID | Confidencialidad #003
-- | --
Fuente | Estímulo
Usuario | Realizar búsqueda que tenga información sensible
Respuesta | Medida de la respuesta
La información brindada cuenta con enmascaramiento de datos | **100% de las veces**

#### **4.2.4 Disponibilidad**

- El sistema debe estar disponible **99.9% del tiempo (7x24x365)**.

ID | Disponibilidad #001
-- | --
Fuente | Estímulo 
Usuario | Utilizar le sistema 
Respuesta | Medida de la respuesta
Sistema operativo y disponible | **99.9% del tiempo (7x24x365)**

- La infraestructura debe contar con redundancia para evitar caídas del servicio.

ID | Disponibilidad #002
-- | --
Fuente | Estímulo 
Usuario | Utilizar el sistema cuando se produjo una caída del servicio 
Respuesta | Medida de la respuesta
Sistema disponible gracias a redundancia | **99.9% del tiempo**

- Se deben implementar mecanismos de recuperación ante fallos con un **RTO (Recovery Time Objective) menor a 5 minutos**.

ID | Disponibilidad #003
-- | --
Fuente | Estímulo 
Usuario | Utilizar el sistema luego de presentarse un fallo en este 
Respuesta | Medida de la respuesta
Sistema recuperado y en funcionamiento | **RTO menor a 5 minutos**

#### **4.2.5 Escalabilidad**
- El sistema debe manejar **mínimo 100 pedidos por minuto** y escalar hasta **400 pedidos por minuto en picos de demanda**.

ID | Escalabilidad #001
-- | --
Fuente | Estímulo
Vendedor o Cliente | Se reciben pedidos a procesar
Respuesta | Medida de la respuesta
El sistema procesa los pedidos | Debe manejar mínimo 100 pedidos por minuto en condiciones normales y escalar hasta 400 pedidos por minuto en picos de demanda

- Debe soportar un incremento del **30% en el número de usuarios simultáneos** sin afectar el rendimiento.

ID | Escalabilidad #002
-- | --
Fuente | Estímulo
Usuario | El usuario opera el sistema
Respuesta | Medida de la respuesta
El sistema soporta el incremento de usuarios sin afectar el rendimiento | Debe mantener un tiempo de respuesta de 2 segundos o menos para operaciones críticas con un incremento del 30% en usuarios simultáneos.

- La arquitectura debe permitir agregar instancias de servidores dinámicamente según la demanda.

ID | Escalabilidad #003
-- | --
Fuente | Estímulo
Usuarios varios | Gran demanda de ingreso a la aplicación, muchos usuarios utilizando el sistema al mismo tiempo
Respuesta | Medida de la respuesta
Instancias de servidores nuevas agregadas automáticamente | Incremental a medida que vaya aumentando la demanda

#### **4.2.6 Latencia**
- El tiempo de registro de un cliente debe ser menor a **1 segundo**.

ID | Latencia #001
-- | --
Fuente | Estímulo
Un usuario final | Se realiza registro de un nuevo cliente
Respuesta | Medida de la respuesta
El sistema procesa y almacena la información del cliente correctamente  | En menos de **1 segundo**.

- La consulta de pedidos debe ejecutarse en menos de **2 segundos**.

ID | Latencia #002
-- | -- 
Fuente | Estímulo
Un usuario final | Se realiza la consulta de pedidos en la plataforma
Respuesta | Medida de la respuesta
LEl sistema recupera y muestra la información de los pedidos correctamente | El tiempo de respuesta no debe superar 2 segundos

- El cálculo de rutas de entrega debe completarse en **menos de 5 segundos**.

ID | Latencia #003
-- | -- 
Fuente | Estímulo
Encargados de logística | Se solicita el cálculo de la mejor ruta de entrega para un pedido
Respuesta | Medida de la respuesta
El sistema procesa la solicitud y devuelve la mejor ruta de entrega | El cálculo debe completarse en menos de **5 segundos**

- El algoritmo de cálculo para la optimización de compras debe generar su resultado en **menos de 4 segundos**.

ID | Latencia #004 
-- | --
Fuente | Estímulo 
Área de compras | Se solicita el cálculo para optimizar las compras de productos 
Respuesta | Medida de la respuesta
El sistema procesa la solicitud y genera el plan de compra óptimo | El cálculo debe completarse en menos de **4 segundos**

#### **4.2.7 Facilidad de Modificación**

ID | Facilidad de Modificación #001 
-- | --
Fuente | Estímulo 
Desarrollador | Se actualizan las reglas tributarias o legales aplicables a la venta de productos en un país
Respuesta | Medida de la respuesta
Se actualiza la regla correctamente | La actualización debe realizarse en menos de **10 horas/hombre**

ID | Facilidad de Modificación #002
-- | --
Fuente | Estímulo 
Desarrollador | Se modifica el algoritmo de cálculo para optimización de compras
Respuesta | Medida de la respuesta
Se modifica el algoritmo correctamente | La actualización debe realizarse en menos de **30 horas/hombre**

ID | Facilidad de Modificación #003
-- | --
Fuente | Estímulo 
Desarrollador | Crear nuevo reporte de ventas
Respuesta | Medida de la respuesta
Se crea el nuevo reporte correctamente | La creación debe realizarse en menos de **1 hora/hombre**

ID | Facilidad de Modificación #004
-- | --
Fuente | Estímulo 
Desarrollador | Se modifica el algoritmo de cálculo de rutas
Respuesta | Medida de la respuesta
Se modifica el algoritmo correctamente | La actualización debe realizarse en menos de **20 horas/hombre**
