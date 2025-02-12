HH

# Diseño del experimento de arquitectura

## Experimento escalabilidad

# **Diseño del Experimento: Prueba de Escalabilidad para el Procesamiento de Pedidos**

## **1. Nombre del Experimento**  
**Prueba de escalabilidad para el procesamiento de pedidos en picos de demanda**  

## **2. Propósito del Experimento**  

### **Objetivo**  
Evaluar la capacidad del sistema para procesar **100 pedidos por minuto** bajo condiciones normales y escalar hasta **400 pedidos por minuto** en momentos de alta demanda, garantizando tiempos de respuesta menores a 2 segundos.  

### **Punto de Sensibilidad a Probar**  
- Evaluar si la infraestructura y el diseño del sistema soportan el escalado horizontal sin degradación del rendimiento.  
- Identificar cuellos de botella en el procesamiento de pedidos y la respuesta de la base de datos.  

## **3. Resultados Esperados**  
1. El sistema debe mantener un **tiempo de respuesta menor a 2 segundos** en el 100% de los casos.  
2. La infraestructura debe escalar dinámicamente para manejar la carga, sin caída de servicio.  
3. La base de datos debe soportar el incremento en las consultas sin afectar el rendimiento.  
4. La tasa de error en la creación de pedidos no debe superar el **0.5%** bajo carga máxima.  

## **4. Recursos Requeridos**  

### **Software**  
- JMeter para pruebas de carga.  
- Prometheus + Grafana para monitoreo de métricas.  
- Python (Flask) para la implementación del backend.  

### **Librerías**  
- Flask + SQLAlchemy para el microservicio de pedidos.  
- Locust o JMeter para pruebas de estrés.  
- Redis para caching y reducción de carga en la base de datos.  

### **Hardware**  
- Se probará en **GCP con Kubernetes** para escalado dinámico.  
- También se realizará una prueba **local en Docker** con múltiples instancias.  

## **5. Elementos de Arquitectura Involucrados**  
- **Microservicio de Pedidos** (Maneja la creación y validación de pedidos).  
- **Base de Datos Postgres** (Almacena los pedidos y consulta disponibilidad de productos).  
- **Cola de Mensajería (RabbitMQ o Pub/Sub)** (Para procesamiento asíncrono de pedidos).  
- **Sistema de Caching (Redis)** (Para reducir carga en la base de datos).  

## **6. Esfuerzo Estimado**  
- **Tiempo total:** 2 semanas.  
- **Horas hombre estimadas:** 80 horas distribuidas en 4 personas.  

---

# **Hipótesis de Diseño**  

## **Punto de Sensibilidad**  
La capacidad del sistema para escalar horizontalmente agregando instancias del microservicio de pedidos sin comprometer la latencia.  

## **Historia de Arquitectura Asociada**  
**Como** arquitecto de software, **cuando** un usuario realice pedidos en el sistema, **dado que** la carga del sistema puede aumentar en picos de demanda, **quiero** que la infraestructura escale dinámicamente para procesar hasta 400 pedidos por minuto sin degradación del rendimiento **para** garantizar una experiencia fluida. **Esto debe suceder el 100% de las veces.**  

## **Nivel de Incertidumbre**  
**Alto** – No hay pruebas previas de carga extrema en el sistema, lo que puede revelar problemas inesperados en la arquitectura.  

---

# **Patrones de Arquitectura Asociados**  

1. **Microservicios** → Permite escalar cada servicio de manera independiente según la demanda.  
2. **Circuit Breaker** → Protege la base de datos evitando sobrecarga en picos de demanda.  
3. **Event-Driven Architecture** → Utiliza colas de mensajes para procesar pedidos de forma asíncrona.  
4. **Autoescalado Horizontal** → Permite que Kubernetes escale instancias del servicio de pedidos según la carga.  

**Asociación con el experimento:**  
Estos patrones permitirán probar si el sistema responde correctamente a la carga y si puede escalar sin afectar el rendimiento.  

---

# **Tácticas de Arquitectura Asociadas**  

1. **Balanceo de Carga** → Distribuye las solicitudes entre múltiples instancias.  
2. **Caching con Redis** → Reduce la cantidad de consultas a la base de datos.  
3. **Colas de Mensajería** → Procesa los pedidos de manera asíncrona para evitar bloqueos.  
4. **Monitoreo y Alertas** → Uso de Prometheus y Grafana para observar métricas en tiempo real.  

---

# **Microservicios Asociados al Experimento**  

| **Microservicio**  | **Propósito** | **Comportamiento** | **Tecnología** |
| --- | --- | --- | --- |
| **Gestión de Pedidos** | Procesar y validar pedidos en tiempo real. | Recibe solicitudes de clientes y almacena en base de datos. | Python (Flask) + PostgreSQL |
| **Cola de Mensajes** | Procesar pedidos de manera asíncrona. | Publica los pedidos en una cola para procesamiento. | RabbitMQ o Pub/Sub |
| **Gestión de Inventarios** | Verificar disponibilidad de productos. | Consulta el stock en base de datos y responde a pedidos. | Python (Flask) + PostgreSQL |
| **Sistema de Caching** | Optimizar tiempos de respuesta. | Almacena información temporalmente para evitar sobrecarga. | Redis |

---

# **Conectores Asociados al Experimento**  

| **Conector** | **Tecnología Asociada** | **Comportamiento Esperado** |
| --- | --- | --- |
| **API Gateway** | Nginx o Traefik | Dirigir tráfico a los microservicios de pedidos e inventarios. |
| **Cola de Mensajes** | RabbitMQ o Pub/Sub | Enviar los pedidos a un worker para procesamiento. |
| **Base de Datos** | PostgreSQL | Mantener la integridad y consistencia de los pedidos. |
| **Sistema de Caching** | Redis | Reducir la carga en la base de datos almacenando respuestas temporales. |

---

# **Ficha de Resumen: Tecnología Asociada**  

| **Tecnología** | **Justificación** |
| --- | --- |
| **Lenguaje de Programación: Python (Flask)** | Ligero y eficiente para microservicios. |
| **Plataforma de Despliegue: GCP (Kubernetes Engine)** | Permite autoescalado y balanceo de carga. |
| **Base de Datos: PostgreSQL** | Maneja concurrencia y transacciones de manera eficiente. |
| **Herramienta de Análisis: JMeter** | Pruebas de carga masivas y reportes de rendimiento. |
| **Librerías y Frameworks:** | Flask, SQLAlchemy, Locust, Prometheus, Grafana, Redis. |

---

# **Distribución de Tareas y Esfuerzo Estimado**  

| **Tarea** | **Responsable** | **Tiempo Estimado** |
| --- | --- | --- |
| Desarrollo del Microservicio de Pedidos | Persona 1 | 20 horas |
| Configuración de la base de datos y caching | Persona 2 | 15 horas |
| Implementación de la cola de mensajería | Persona 3 | 15 horas |
| Pruebas de carga con JMeter y Locust | Persona 4 | 10 horas |
| Configuración de Kubernetes y autoescalado | Persona 1 y 2 | 10 horas |
| Monitoreo y métricas con Prometheus y Grafana | Persona 3 y 4 | 10 horas |

**Total estimado:** **80 horas** distribuidas en 4 personas.  
