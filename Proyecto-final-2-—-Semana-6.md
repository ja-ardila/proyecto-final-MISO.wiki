# Configuración del ambiente de trabajo DevOps

## Parametrización de integración continua / despliegue continuo

En el proceso de integración y despliegue continuo, se implementó GitHub Actions como herramienta de automatización. Para garantizar una gestión eficiente de la infraestructura y los microservicios, se definieron los siguientes pipelines:

* Microservicios: Se estableció un pipeline individual para cada microservicio del proyecto, permitiendo su construcción y despliegue de manera independiente.

* Bases de datos: Se creó un pipeline dedicado para la gestión y despliegue de las bases de datos, asegurando consistencia en su configuración y actualización.

* API Gateway (NGINX): Se implementó un pipeline específico para la implementación y actualización del API Gateway, facilitando la administración del tráfico entre microservicios.

* Orquestador: Se diseñó un pipeline con el propósito de coordinar y asegurar la ejecución secuencial de los diferentes pipelines, garantizando un despliegue ordenado y sin dependencias conflictivas.

* Pruebas unitarias: Se configuró un pipeline para la ejecución automatizada de pruebas unitarias, con el objetivo de validar la calidad del código antes de su integración en el entorno de producción.

* Eliminación de infraestructura: Se estableció un pipeline dedicado a la eliminación controlada de la infraestructura existente cuando fuese necesario, asegurando una limpieza adecuada de los recursos en la nube.

* Frontend: Se configuró un pipeline que permite el despliegue del frontend, con el objetivo de desplegar de forma eficiente la aplicación.

Esta estrategia de automatización permitió optimizar el proceso de despliegue, reducir errores manuales y mejorar la eficiencia operativa en el desarrollo del proyecto.

[Github Actions Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/actions)

[GitHub Actions Frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/actions/)

[GitHub Actions Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/actions)

***

## Sprint Backlog y asignación por integrante

[Sprint 3](https://uniandes-team-qxwnfgzj.atlassian.net/issues/PFM-417?jql=project%20%3D%20PFM%20AND%20sprint%20%3D%2043%20ORDER%20BY%20status%20ASC%2C%20summary%20ASC)

***

## Commits / pullrequest

* [Commits Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/commits/develop/)

* [Commits Frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/commits/develop/)

* [Commits Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/commits/develop/)

***

* [Pullrequest Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/pulls?q=is%3Apr+is%3Aclosed)


***

## Flujo de trabajo y estrategia de versionamiento

En el proyecto se utiliza gitflow:

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo24/assets/142246687/de16d77f-ddb3-4bc8-9c42-86b7e62a1deb)
* https://es.slideshare.net/lioramilbaum/community-live-1

  
Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|release/vX.X | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|develop   | En esta rama se integran los cambios desarrollados en cada feature. |
|feature/id_historia | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

* Al finalizar cada feature, el responsable de la HU realizará un pullrequest a la rama develop, el cual debe ser aprobado por al menos 1 integrante del equipo diferente al que realizó dicho pullrequest. El pullrequest podrá ser solicitado únicamente si el pipeline de pruebas unitarias finaliza de forma exitosa, cumpliendo el porcentaje de cobertura definido (80%).

***

## Ejecución de pruebas

[Pipeline pruebas unitarias backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/actions/workflows/test-coverage.yml)

[Pipeline pruebas unitarias frontend web](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/actions/workflows/test-coverage.yml)

[Pipeline pruebas unitarias frontend móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/actions/workflows/test-coverage.yml)

[Documentación Postman](https://documenter.getpostman.com/view/30380766/2sB2cPjkEd)

[Pruebas E2E](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/Ec0Xn-4EBfRKg5kYk8eES0gBOfe8Vvl064q32Erl5jjzXQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gXI83B)

[Pruebas de carga](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/EWDmXzTdhVdJnVePmArPtTkBsdjUz4eC5P7piqG9frgH6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8FpBhx)

***

# Evidencias de avance semanal

## Burndown chart

[Gráfica](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2/reports/burndown-chart?sprint=43&estimate=field_customfield_10036)

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/f02efd0d-df76-4edb-b0f0-1f525c247218" />


## Velocity chart

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/da2f9b2b-4832-4613-941f-0ebf7e3fd1fc" />

## Value chart

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/fe78a34a-ea7e-4f5f-b629-824e3d7b27fc" />

## Tablero del Proyecto

[Tablero](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2?assignee=712020%3A299ee6b1-6d0b-4da0-a4aa-db78c18d7f4b)