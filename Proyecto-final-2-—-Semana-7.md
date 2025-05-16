# Evidencias de avance DevOps

## Commits / pullrequest

* [Commits Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/commits/main/)

* [Commits Frontend Web](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/commits/main/)

* [Commits Frontend Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/commits/main/)

***

* [Pullrequest Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Frontend Web](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Frontend Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/pulls?q=is%3Apr+is%3Aclosed)


***

## Flujo de trabajo y estrategia de versionamiento

En el proyecto se utilizará gitflow:

<img width="553" alt="image" src="https://github.com/user-attachments/assets/0e214c8e-ac5e-4617-9e09-4a66591c33ca" />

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

[Pruebas E2E](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/EdOLAUC8z5VIl_EohsvMuysBXIEynrbq6A1fOsVIUqvnGw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=5FPtBf)

[Pruebas de Carga](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/EQDPWBFZ8yBIsbhZhlE1BZ8B8OKPz8tkD1eJAedYda2m-Q)

[Documentación Postman](https://documenter.getpostman.com/view/30380766/2sB2cPjkEd)

[Pruebas de accesibilidad web](Pruebas-de-accesibilidad-web)

[Archivo pruebas rendimiento Lighthouse](https://github.com/user-attachments/files/19925336/localhost_4200-20250424T192922.json)

***

# Evidencias de cierre sprint

## Burndown chart

[Gráfica](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2/reports/burndown-chart?sprint=42&estimate=field_customfield_10036)


## Velocity chart

<img width="1285" alt="Captura de pantalla 2025-05-15 a la(s) 6 55 16 p m" src="https://github.com/user-attachments/assets/5d7b41e7-2cc6-442b-927c-531715eb717c" />

## Value chart

<img width="1284" alt="Captura de pantalla 2025-05-15 a la(s) 6 58 20 p m" src="https://github.com/user-attachments/assets/7e1b9e8e-6def-4731-83cd-8c1cd7c31301" />

## Releaseburndown chart 

<img width="1285" alt="Captura de pantalla 2025-05-15 a la(s) 6 59 21 p m" src="https://github.com/user-attachments/assets/f31c8170-8866-4dd8-89d9-4ad2b281a63a" />

## Codecoverage chart

### Backend

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/899f84f3-5905-4787-95b4-6c24e88a35d2" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b4f4cd23-0060-4d81-8218-606107f4eaaf" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/11ad1c6c-61d8-4e65-9be0-718f8d58380d" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c1532f94-3b9f-4280-9553-83611413c2c3" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c20f2b3a-23ec-41bb-a105-a0f2a87fbd3b" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2f5a5b2e-00aa-4769-88ca-c726b8f7b959" />

### Frontend Web

### Frontend Móvil

## Retrospectiva

[Estrella de mar](https://miro.com/app/board/uXjVI0ojSB8=/)

# Documentación del producto final

## Documentación técnica del producto

[Documentación Técnica de proyecto CCP](https://github.com/user-attachments/files/20235608/Documentacion.Tecnica.de.proyecto.CCP.pdf)

## Instructivo de usuario para el uso del producto

# Tablero del Proyecto

[Tablero](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2)
