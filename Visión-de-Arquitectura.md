## Visión de Arquitectura


## **1. Problema de Negocio**

CCP tiene diversos desafíos a nivel operativo en la gestión de su cadena de suministro, ventas y logística que impactan su rentabilidad y satisfacción del cliente. La gestión de compras es deficiente, debido a adquisiciones excesivas de productos de baja demanda y escasez de productos de alta rotación, lo cual genera pérdidas anuales de USD $450,000 por el inventario desactualizado o alimentos perecederos vencidos. Además, al no tener una visibilidad en tiempo real del stock disponible genera errores en pedidos y retrasos en las entregas. A nivel de ventas y atención al cliente, los vendedores no tienen herramientas para registrar los pedidos de manera precisa. Asimismo, la distribución y logística presentan fallas en la optimización de rutas, envíos incorrectos y pérdidas por robo o deterioro de mercancía, afectando la promesa de entrega en 48 horas. Finalmente, el manejo de pagos y cobros es riesgoso, ya que los conductores utilizan efectivo, exponiendo a la empresa a problemas de seguridad y posible mal uso del dinero recolectado. 
El impacto en el negocio de estas deficiencias afecta directamente en la rentabilidad de CCP, incrementando costos operativos y reduciendo la satisfacción del cliente. Actualmente, la empresa pierde aproximadamente USD $800,000 anuales por errores en la entrega y busca reducir esta cifra en un 10% en los próximos dos años.


---

## **2. Objetivos de Stakeholders**
1. **Director General de CCP:**  
   - Expandir la participación en el mercado en 3% anual durante los próximos 4 años.  
   - Reducir en un 10% los costos por errores en las entregas en los próximos 2 años.
   - Reducir en un 60% las pérdidas por productos perecederos vencidos en el siguiente año.
   - Mejorar la cobertura en zonas remotas con entregas más eficientes.
2. **Director de Compras de CCP:**  
   - Optimizar la combinación de productos y cantidades compradas para evitar excedentes o escasez.
   - Obtener visibilidad clara del portafolio de productos disponibles y su demanda real.
   - Reducir pérdidas por productos perecederos mal almacenados o vencidos.
3. **Directora de Ventas de CCP:**  
   - Proveer herramientas a los vendedores para mejorar la gestión de pedidos y clientes.
   - Mejorar la precisión del inventario disponible para evitar ofrecer productos inexistentes.
   -  Usar la información del mercado para recomendar productos adecuados a cada cliente.  
4. **Director de Logística de CCP:**  
   - Reducir las pérdidas por robos de mercancía y errores en la preparación de pedidos.
   - Mejorar la seguridad en la recolección de pagos para minimizar riesgos financieros.
   - Optimizar la planificación de envíos y rutas de entrega.
---

## **3. Riesgos**

* Falta de integración con sistemas existentes.  
* Fallas en la sincronización de inventarios en tiempo real.    
* Baja adopción del sistema por los vendedores.  
* Problemas en la planificación de rutas de entrega. 
* Brechas de seguridad en la gestión de pagos. 
* Retrasos en la implementación debido a restricciones de tiempo. 
* Falta de escalabilidad para procesar picos de demanda. 

---

## **4. Restricciones de Negocio**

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

## **5. Restricciones de Tecnología**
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

## **6. Esfuerzo estimado**
PRIMERA PARTE 

![image](https://github.com/user-attachments/assets/2106912f-cd0f-463b-8090-06a21d73afb4)

SEGUNDA PARTE

![image](https://github.com/user-attachments/assets/cca08884-436b-4c0b-b12b-045bbc57f2e2)

### Teniendo en cuenta que se tienen 4 desarrolladores con 10 horas a la semana, para un total 40 horas semanales. Al finalizar el proyecto se estima un total de 640 horas.
---

## **7.  Modelo de contexto**
![Trabajo_final-Contexto drawio](https://github.com/user-attachments/assets/47d7e7f1-df7d-493d-aa04-de66c5132311)

---

## **8.  Modelo de Dominio**
![Trabajo_final-Dominio drawio](https://github.com/user-attachments/assets/247d6321-e4bb-415a-80ee-b138f8f9ce1d)

---

## **9.  Modelo de Componentes**

![CCP-MISO](https://github.com/user-attachments/assets/0a9d9235-c39c-457f-84d7-bb06a81afe77)


---

## **10.  Modelo de Despliegue**
![Diagrama Despliegue proyecto final](https://github.com/user-attachments/assets/b6956372-097f-45d4-9ee1-cfb8113b9f56)


---


