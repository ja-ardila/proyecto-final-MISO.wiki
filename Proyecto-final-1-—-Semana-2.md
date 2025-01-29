# **Semana 2**
## Hoja de trabajo con objetivos, restricciones y requisitos de calidad

## **1. Objetivos**
### **1.1 Optimización del proceso de compras**
- Implementar un módulo de compras que permita gestionar proveedores, productos y pedidos de manera eficiente.  
- Reducir en un **10% los costos por errores en pedidos** en los próximos dos años.  

### **1.2 Automatización y control de inventarios**
- Implementar un sistema que registre el ingreso y salida de productos en bodegas en tiempo real.  
- Disminuir en un **60% las pérdidas por productos perecederos** en un año.  

### **1.3 Mejoras en la fuerza de ventas**
- Dotar a los vendedores de una app móvil que les permita registrar pedidos en línea, consultar inventarios en tiempo real y optimizar rutas de visita.  
- Asegurar la disponibilidad del sistema en un **99.9% (7x24x365).**  

### **1.4 Optimización de la logística y entregas**
- Implementar una aplicación web para la gestión de entregas y rutas.  
- Reducir en un **15% los costos de transporte** optimizando la distribución de productos.  

### **1.5 Mejorar la experiencia del cliente**
- Proveer una app móvil para clientes que permita la consulta y gestión de pedidos de forma autónoma.  
- Asegurar que **el tiempo de registro de un cliente sea menor a 1 segundo** y la consulta de pedidos menor a 2 segundos.  

---

## **2. Restricciones de Negocio**
1. **Tiempo de entrega del prototipo:**  
   - **16 semanas** para diseñar y desarrollar una versión funcional del sistema.  
2. **Capacidad del equipo:**  
   - **Máximo 4 personas en planeación, diseño y arquitectura** durante las primeras 8 semanas.  
   - **Máximo 4 personas en desarrollo** durante las siguientes 8 semanas.  
3. **Presupuesto limitado:**  
   - Se debe priorizar funcionalidades esenciales para el prototipo.  
4. **Cumplimiento de normativas comerciales y tributarias:**  
   - Adaptación a las regulaciones de los 5 países donde opera CCP.  
5. **Escalabilidad del sistema:**  
   - El sistema debe soportar **mínimo 100 pedidos por minuto** con capacidad de escalar a **400 pedidos por minuto en picos de demanda.**  

---

## **3. Restricciones de Tecnología**
1. **Integración con sistemas existentes:**  
   - El sistema debe integrarse con los módulos de inventario, compras y ventas actuales.  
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
### **4.1 Seguridad**
- Todas las transacciones deben estar cifradas con **TLS 1.2 o superior** para proteger la información del negocio.
- Implementación de **OAuth 2.0** para la autenticación y autorización de usuarios.
- Los accesos al sistema deben ser registrados en logs auditables con un tiempo de retención de **6 meses**.

### **4.2 Integración**
- El sistema debe permitir la integración del módulo de compras con los módulos de inventario y ventas en **menos de 2 segundos**.
- La modificación de reglas tributarias y comerciales debe realizarse en **menos de 10 horas/hombre**.
- La información del inventario debe actualizarse en tiempo real con cada nuevo pedido o ajuste de stock.
- El algoritmo de cálculo para la optimización de compras debe poder ser modificado, actualizado o mejorado en **menos de 30 horas/hombre**.

### **4.3 Confidencialidad**
- Los datos de clientes y proveedores deben estar cifrados en reposo y en tránsito.
- Solo usuarios con permisos específicos podrán acceder a información sensible.
- Implementación de enmascaramiento de datos en consultas que contengan información sensible.

### **4.4 Disponibilidad**
- El sistema debe estar disponible **99.9% del tiempo (7x24x365)**.
- La infraestructura debe contar con redundancia para evitar caídas del servicio.
- Se deben implementar mecanismos de recuperación ante fallos con un **RTO (Recovery Time Objective) menor a 5 minutos**.

### **4.5 Escalabilidad**
- El sistema debe manejar **mínimo 100 pedidos por minuto** y escalar hasta **400 pedidos por minuto en picos de demanda**.
- Debe soportar un incremento del **30% en el número de usuarios simultáneos** sin afectar el rendimiento.
- La arquitectura debe permitir agregar instancias de servidores dinámicamente según la demanda.

### **4.6 Latencia**
- El tiempo de registro de un cliente debe ser menor a **1 segundo**.
- La consulta de pedidos debe ejecutarse en menos de **2 segundos**.
- El cálculo de rutas de entrega debe completarse en **menos de 5 segundos**.
- El algoritmo de cálculo para la optimización de compras debe generar su resultado en **menos de 4 segundos**.
