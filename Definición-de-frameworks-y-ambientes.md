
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
