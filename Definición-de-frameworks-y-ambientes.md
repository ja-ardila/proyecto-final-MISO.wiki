
## **1. Frameworks para pruebas**
1. **Backend:**  
   - pytest: Framework de testing para Python que permite escribir pruebas de manera sencilla y estructurada.  
   - pytest-flask: Extensión de pytest para pruebas en aplicaciones Flask, proporcionando fixtures y utilidades para probar endpoints.
   - pytest-mock: Integración con unittest.mock para facilitar la creación de mocks en las pruebas.
   - pytest-postgresql: Permite realizar pruebas con PostgreSQL en memoria o dentro de contenedores.
2. **Frontend (Web y Móvil):**  
   - Jest: framework de testing desarrollado por Facebook, diseñado para aplicaciones en JavaScript y TypeScript. Se utiliza para pruebas unitarias en Angular e Ionic, ofreciendo una ejecución rápida y confiable. Para garantizar la compatibilidad con Angular, emplea jest-preset-angular, que proporciona configuraciones y mocks específicos para facilitar las pruebas en este framework.
   - Cypress: framework de pruebas end-to-end (E2E) que permite simular interacciones de usuario en el navegador, siendo ideal para probar aplicaciones desarrolladas con Angular e Ionic, asegurando su correcto funcionamiento en entornos reales.
   - Appium (solo móvil): herramienta para pruebas end-to-end (E2E) en dispositivos físicos o emuladores, compatible con aplicaciones híbridas como las desarrolladas con Ionic, permitiendo automatizar interacciones en entornos móviles.
3. **Pruebas de carga y estrés:**  
   - Appium: herramienta para pruebas end-to-end (E2E) en dispositivos físicos o emuladores, compatible con aplicaciones híbridas como las desarrolladas con Ionic, permitiendo automatizar interacciones en entornos móviles.
   - k6: framework basado en JavaScript para pruebas de carga que permite escribir scripts de forma sencilla y se integra fácilmente con CI/CD, facilitando la ejecución de pruebas automáticas de rendimiento en entornos escalables.
   
---


## **2. Framework para el componente web**
1. **Desarrollo:**  
   - Angular: Framework basado en TypeScript para la construcción de aplicaciones SPA.  
   - RxJS para manejo de programación reactiva.
   - Material UI y Tailwind CSS para diseño de componentes.
2. **Pruebas(Web y Móvil):**  
   - Jest: framework de testing desarrollado por Facebook, diseñado para aplicaciones en JavaScript y TypeScript. Se utiliza para pruebas unitarias en Angular e Ionic, ofreciendo una ejecución rápida y confiable. Para garantizar la compatibilidad con Angular, emplea jest-preset-angular, que proporciona configuraciones y mocks específicos para facilitar las pruebas en este framework.
   - Cypress: framework de pruebas end-to-end (E2E) que permite simular interacciones de usuario en el navegador, siendo ideal para probar aplicaciones desarrolladas con Angular e Ionic, asegurando su correcto funcionamiento en entornos reales.   

---

## **3. Framework para el componente móvil**
1. **Desarrollo:**  
   - Angular + Ionic: Ionic se basa en Angular para desarrollar aplicaciones híbridas y con el uso de Capacitor para acceder a funcionalidades nativas del dispositivo.    
2. **Pruebas(Web y Móvil):**  
   - Jest: framework de testing desarrollado por Facebook, diseñado para aplicaciones en JavaScript y TypeScript. Se utiliza para pruebas unitarias en Angular e Ionic, ofreciendo una ejecución rápida y confiable. Para garantizar la compatibilidad con Angular, emplea jest-preset-angular, que proporciona configuraciones y mocks específicos para facilitar las pruebas en este framework.
   - Cypress: framework de pruebas end-to-end (E2E) que permite simular interacciones de usuario en el navegador, siendo ideal para probar aplicaciones desarrolladas con Angular e Ionic, asegurando su correcto funcionamiento en entornos reales.
   - Appium (solo móvil): herramienta para pruebas end-to-end (E2E) en dispositivos físicos o emuladores, compatible con aplicaciones híbridas como las desarrolladas con Ionic, permitiendo automatizar interacciones en entornos móviles.

---

## **4. Infraestructura en Google Cloud**
1. **Backend en GCP:**  
   - Cloud Run: Plataforma serverless para ejecutar contenedores sin preocuparse por la infraestructura, escalable y pago por uso.  
   - Cloud SQL paraPostgreSQL: Base de datos administrada por Google que soporta backups automáticos y alta disponibilidad. 
2. **Herramientas para pruebas en la nube**  
   - GitHub Actions o GitLab CI (CI/CD): Pipelines de automatización para correr tests antes del despliegue
   - Cloud Build (Ejecución de pruebas en pipelines): Servicio en GCP para construir y probar aplicaciones en contenedores.
   - Cloud Logging y Cloud Monitoring (Monitoreo y Logs): Proporciona métricas detalladas sobre el rendimiento de los servicios.

---