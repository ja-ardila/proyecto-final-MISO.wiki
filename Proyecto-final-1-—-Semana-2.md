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
   - **Máximo 4 personas en arquitectura** durante las primeras 8 semanas.  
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
   - **Backend:** Node.js o Python (Flask/Django)  
   - **Base de datos:** PostgreSQL o MongoDB  
   - **Frontend web:** Angular o React  
   - **Aplicación móvil:** Flutter o React Native  
   - **Infraestructura:** Google Cloud o AWS  

---

## **4. Requisitos de Calidad**
### **4.1 Disponibilidad**
- El sistema debe estar disponible **99.9% del tiempo (7x24x365).**  

### **4.2 Tiempo de Respuesta**
- **Registro de cliente menor a 1 segundo.**  
- **Consulta de pedidos menor a 2 segundos.**  
- **Cálculo de rutas de entrega en menos de 5 segundos.**  

### **4.3 Seguridad**
- Todas las transacciones deben estar cifradas con **TLS 1.2 o superior.**  
- El acceso debe ser controlado con **OAuth 2.0.**  

### **4.4 Escalabilidad**
- El sistema debe manejar **mínimo 100 pedidos por minuto** y escalar hasta **400 pedidos por minuto en picos de demanda.**  

### **4.5 Integración y Mantenibilidad**
- El sistema debe permitir modificaciones en reglas tributarias en **menos de 10 horas/hombre.**  
