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
- Uptrace para monitoreo de métricas.
- Python (Flask) para la implementación del backend.

### **Librerías**
- Flask + SQLAlchemy para el microservicio de pedidos.
- JMeter para pruebas de estrés.

### **Hardware**
- Se probará en **Cloud Run** para escalado dinámico.

## **5. Elementos de Arquitectura Involucrados**
- **Microservicio de Pedidos** (Maneja la creación y validación de pedidos).
- **Base de Datos Postgres** (Almacena los pedidos y consulta disponibilidad de productos).

## **6. Esfuerzo Estimado**
- **Tiempo total:** 2 semanas.
- **Horas hombre estimadas:** 15 horas distribuidas en 4 personas.

---

## **Hipótesis de Diseño**

### **Punto de Sensibilidad**
La capacidad del sistema para escalar horizontalmente agregando instancias del microservicio de pedidos sin comprometer la latencia. Se espera probar la escalabilidad.

### **Historia de Arquitectura Asociada**  
**Como** usuario, **cuando** realice pedidos en el sistema, **dado que** la carga del sistema puede aumentar en picos de demanda, **quiero** que la infraestructura escale dinámicamente para procesar hasta 400 pedidos por minuto sin degradación del rendimiento **para** garantizar una experiencia fluida. **Esto debe suceder el 100% de las veces.**

### **Nivel de Incertidumbre**  
**Alto** – No hay pruebas previas de carga extrema en el sistema, lo que puede revelar problemas inesperados en la arquitectura.  

---

## **Patrones de Arquitectura Asociados**

1. **Microservicios** → Permite escalar cada servicio de manera independiente según la demanda.
2. **Autoescalado Horizontal** → Permite que Cloud Run escale instancias del servicio de pedidos según la carga.

**Asociación con el experimento:**
Estos patrones permitirán probar si el sistema responde correctamente a la carga y si puede escalar sin afectar el rendimiento.

---

## **Tácticas de Arquitectura Asociadas**

1. **Balanceo de Carga** → Distribuye las solicitudes entre múltiples instancias.

---

## **Microservicios Asociados al Experimento**  

| **Microservicio**  | **Propósito** | **Comportamiento** | **Tecnología** |
| --- | --- | --- | --- |
| **Gestor de ventas** | Procesar y validar pedidos en tiempo real. | Recibe solicitudes de clientes y almacena en base de datos. | Python (Flask) + PostgreSQL |
| **Gestor de Productos** | Verificar disponibilidad de productos. | Consulta el stock en base de datos y responde a pedidos. | Python (Flask) + PostgreSQL |

---

## **Conectores Asociados al Experimento**  

| **Conector** | **Tecnología Asociada** | **Comportamiento Esperado** |
| --- | --- | --- |
| **API Gateway** | Google Cloud API Gateway | Dirigir tráfico a los microservicios de ventas y productos. |
| **Base de Datos** | PostgreSQL | Mantener la integridad y consistencia de los pedidos. |

---

## **Ficha de Resumen: Tecnología Asociada**  

| **Tecnología** | **Justificación** |
| --- | --- |
| **Lenguaje de Programación: Python (Flask)** | Ligero y eficiente para microservicios. |
| **Plataforma de Despliegue: GCP (Cloud Run)** | Permite autoescalado y balanceo de carga. |
| **Base de Datos: PostgreSQL** | Maneja concurrencia y transacciones de manera eficiente. |
| **Herramienta de Análisis: JMeter** | Pruebas de carga masivas y reportes de rendimiento. |
| **Librerías y Frameworks:** | Flask, SQLAlchemy, Uptrace. |

---

## **Distribución de Tareas y Esfuerzo Estimado**  

| **Tarea** | **Responsable** | **Tiempo Estimado** |
| --- | --- | --- |
| Desarrollo del Microservicios de Ventas y Productos | Carlos Tiguaque y Juan Camilo Villada | 6 horas |
| Configuración de la base de datos | Juan Camilo Villada | 1 hora |
| Pruebas de carga con JMeter | Juan Andrés Ardila | 3 horas |
| Configuración de Cloud Run y autoescalado | Lucía Colorado | 3 horas |
| Monitoreo y métricas con Uptrace | Lucía Colorado y Carlos Tiguaque | 2 horas |

**Total estimado:** **15 horas** distribuidas en 4 personas.  

***

# **Diseño del Experimento: Prueba de Latencia para la Consulta de Pedidos**

## **1. Nombre del Experimento**
**Prueba de latencia para la consulta de pedidos en condiciones de carga variable**

## **2. Propósito del Experimento**

### **Objetivo**
Medir el tiempo de respuesta de la API de consulta de pedidos bajo diferentes niveles de carga y determinar si el sistema mantiene tiempos de respuesta de 2 segundos.

### **Punto de Sensibilidad a Probar**
- Evaluar si el sistema puede mantener un tiempo de respuesta menor a 1s para consultas de pedidos en condiciones normales y hasta 2 segundo en momentos de alta carga.
- Identificar cuellos de botella en la base de datos que puedan afectar la latencia.
- Analizar el impacto del tamaño de la base de datos en la latencia de consulta.

## **3. Resultados Esperados**
1. La API de consulta de pedidos debe responder en menos de 2 segundos en el 99% de los casos bajo carga normal.
2. En carga máxima, el tiempo de respuesta no debe superar 2 segundos en el 95% de los casos.
3. La tasa de error en las consultas no debe exceder el 0.5% en ningún escenario.

## **4. Recursos Requeridos**

### **Software**
- JMeter para pruebas de carga.
- Uptrace para monitoreo de métricas.
- Python (Flask) para la implementación del backend.

### **Librerías**
- Flask + SQLAlchemy para el microservicio de pedidos.
- JMeter para pruebas de estrés.

### **Hardware**
- Se probará en **Cloud Run** para escalado dinámico.

## **5. Elementos de Arquitectura Involucrados**
- **Microservicio de Pedidos** (Maneja la creación y validación de pedidos).
- **Base de Datos Postgres** (Almacena los pedidos y consulta disponibilidad de productos).
- **ApiGateway** (Gestiona las solicitudes y balancea la carga).

## **6. Esfuerzo Estimado**
- **Tiempo total:** 2 semanas.
- **Horas hombre estimadas:** 9 horas distribuidas en 4 personas.

---

## **Hipótesis de Diseño**

### **Punto de Sensibilidad**
La capacidad del sistema para manejar consultas simultáneas sin afectar la latencia. Se espera que el sistema escale y mantenga tiempos de respuesta dentro de los umbrales definidos.

### **Historia de Arquitectura Asociada**  
**Como** usuario, **cuando** consulte los pedidos en el sistema, **dado que** la carga del sistema puede aumentar en picos de demanda, **quiero** q que la respuesta sea rápida y consistente, incluso en momentos de alta demanda, **para** garantizar una experiencia fluida. **Esto debe suceder el 100% de las veces.**

### **Nivel de Incertidumbre**  
**Alto** – No hay pruebas previas de carga extrema en el sistema, lo que puede revelar problemas inesperados en la arquitectura.  

---

## **Patrones de Arquitectura Asociados**

1. **Microservicios** → Permite escalar cada servicio de manera independiente según la demanda.
2. **Autoescalado Horizontal** → Permite que Cloud Run escale instancias del servicio de pedidos según la carga.
3. **Balanceo de Carga** → Distribuye solicitudes entre múltiples instancias del microservicio de pedidos.

**Asociación con el experimento:**
Estos patrones permitirán probar si el sistema responde correctamente a la carga y si puede escalar sin afectar el rendimiento.

---

## **Tácticas de Arquitectura Asociadas**

1. **Balanceo de Carga** → Distribuye las solicitudes entre múltiples instancias.

---

## **Microservicios Asociados al Experimento**  

| **Microservicio**  | **Propósito** | **Comportamiento** | **Tecnología** |
| --- | --- | --- | --- |
| **Gestor de ventas** | Procesar y validar pedidos en tiempo real. | Recibe solicitudes de clientes y almacena en base de datos. | Python (Flask) + PostgreSQL |
| **Gestor de Productos** | Verificar disponibilidad de productos. | Consulta el stock en base de datos y responde a pedidos. | Python (Flask) + PostgreSQL |

---

## **Conectores Asociados al Experimento**  

| **Conector** | **Tecnología Asociada** | **Comportamiento Esperado** |
| --- | --- | --- |
| **API Gateway** | Google Cloud API Gateway | Dirigir tráfico a los microservicios de ventas y productos. |
| **Base de Datos** | PostgreSQL | Mantener la integridad y consistencia de los pedidos. |

---

## **Ficha de Resumen: Tecnología Asociada**  

| **Tecnología** | **Justificación** |
| --- | --- |
| **Lenguaje de Programación: Python (Flask)** | Ligero y eficiente para microservicios. |
| **Plataforma de Despliegue: GCP (Cloud Run)** | Permite autoescalado y balanceo de carga. |
| **Base de Datos: PostgreSQL** | Maneja concurrencia y transacciones de manera eficiente. |
| **Herramienta de Análisis: JMeter** | Pruebas de carga masivas y reportes de rendimiento. |
| **Librerías y Frameworks:** | Flask, SQLAlchemy, Uptrace. |

---

## **Distribución de Tareas y Esfuerzo Estimado**  

| **Tarea** | **Responsable** | **Tiempo Estimado** |
| --- | --- | --- |
| Desarrollo del Microservicios de Ventas y Productos | Carlos Tiguaque y Juan Camilo Villada | 3 horas |
| Configuración de la base de datos | Juan Camilo Villada | 1 hora |
| Pruebas de carga con JMeter | Juan Andrés Ardila | 2 horas |
| Configuración de Cloud Run y autoescalado | Lucía Colorado | 2 horas |
| Monitoreo y métricas con Uptrace | Lucía Colorado y Carlos Tiguaque | 1 horas |

**Total estimado:** **9 horas** distribuidas en 4 personas.


***


# **Diseño del Experimento: Prueba de Facilidad de Modificación de servicio de Pedidos**

## **1. Nombre del Experimento**
**Medición del tiempo de despliegue de una nueva funcionalidad en el sistema de pedidos.**

## **2. Propósito del Experimento**

### **Objetivo**
Evaluar la facilidad y rapidez con la que se puede modificar, probar y desplegar una nueva funcionalidad en el sistema, asegurando que el tiempo total de despliegue no supere 1 hora.

### **Punto de Sensibilidad a Probar**
- Evaluar cuánto tiempo toma desplegar una funcionalidad menor.
- Medir el tiempo necesario para realizar la integración en el pipeline CI/CD y desplegar en producción.
- Verificar si la nueva funcionalidad afecta otros microservicios o si la modularidad del sistema permite cambios aislados.

## **3. Resultados Esperados**
1. El despliegue en Cloud Run, incluyendo validaciones en CI/CD, no debe superar 1 hora.
2. No debe haber fallas en otros microservicios tras la implementación.

## **4. Recursos Requeridos**

### **Software**
- GitHub Actions para CI/CD.
- Postman para pruebas de API.
- Python (Flask) para la implementación del backend.

### **Librerías**
- Flask + SQLAlchemy para el microservicio de pedidos.
- Pytest para pruebas automatizadas.

### **Hardware**
- Se probará en **Cloud Run**.

## **5. Elementos de Arquitectura Involucrados**
- **Microservicio de Pedidos** (Maneja la creación y validación de pedidos).
- **Base de Datos Postgres** (Almacena los pedidos y consulta disponibilidad de productos).
- **Pipeline CI/CD, GitHub Actions y Cloud Run** (Maneja la integración y despliegue automático).


## **6. Esfuerzo Estimado**
- **Tiempo total:** 8 horas.
- **Horas hombre estimadas:** 8 horas distribuidas en 4 personas.

---

## **Hipótesis de Diseño**

### **Punto de Sensibilidad**
La modularidad del sistema debe permitir realizar cambios sin afectar otros microservicios.

### **Historia de Arquitectura Asociada**
**Como** desarrollador, cuando agrego nuevas funcionalidades, **dado que** el sistema debe permitir cambios rápidos sin impacto en otros módulos, **quiero** que los despliegues desarrollados puedan ser desplegados en menos de 1 hora **para** disponibilizar nuevas funcionalidades de forma sencilla.

### **Nivel de Incertidumbre**  
**Medio** – Se han realizado cambios previos, pero no se ha medido el tiempo exacto requerido para desplegar en GCP.
---

## **Patrones de Arquitectura Asociados**

1. **Microservicios** → Permite escalar cada servicio de manera independiente según la demanda.

**Asociación con el experimento:**
Estos patrones permitirán probar si el sistema responde correctamente a la carga y si puede desplegar de forma ágil.

---

## **Tácticas de Arquitectura Asociadas**


---

## **Microservicios Asociados al Experimento**  

| **Microservicio**  | **Propósito** | **Comportamiento** | **Tecnología** |
| --- | --- | --- | --- |
| **Gestor de ventas** | Procesar y validar pedidos en tiempo real. | Recibe solicitudes de clientes y almacena en base de datos. | Python (Flask) + PostgreSQL |

---

## **Conectores Asociados al Experimento**  

| **Conector** | **Tecnología Asociada** | **Comportamiento Esperado** |
| --- | --- | --- |
| **API Gateway** | Google Cloud API Gateway | Dirigir tráfico a los microservicios de ventas y productos. |
| **Base de Datos** | PostgreSQL | Mantener la integridad y consistencia de los pedidos. |

---

## **Ficha de Resumen: Tecnología Asociada**  

| **Tecnología** | **Justificación** |
| --- | --- |
| **Lenguaje de Programación: Python (Flask)** | Ligero y eficiente para microservicios. |
| **Plataforma de Despliegue: GCP (Cloud Run), GitActions CI/CD** | Permite realizar CI/CD. |
| **Base de Datos: PostgreSQL** | Maneja concurrencia y transacciones de manera eficiente. |
| **Librerías y Frameworks:** | Flask, SQLAlchemy. |

---

## **Distribución de Tareas y Esfuerzo Estimado**  

| **Tarea** | **Responsable** | **Tiempo Estimado** |
| --- | --- | --- |
| Desarrollo del Microservicios de Ventas y Productos | Lúcia Colorado | 1 horas |
| Pruebas Unitarias del Microservicios de Ventas y Productos | Juan Camilo Villada | 1 horas |
| Configuración de CI y CD | Carlos Tiguaque | 4 hora |
| Ejecución y despliegue | Juan Andrés Ardila | 2 horas |

**Total estimado:** **8 horas** distribuidas en 4 personas.  

