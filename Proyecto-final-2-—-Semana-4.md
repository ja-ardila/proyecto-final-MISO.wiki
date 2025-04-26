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

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/3267345d-9479-4f20-bfd3-f7338fc7fdcc" />

## Velocity chart

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/3ccf8e18-05d5-461e-a06b-1d6f14d8f5b5" />


## Value chart

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/af79b625-09b5-4dd2-819b-1d5104dc5fdd" />


## Releaseburndown chart 

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/004e73e1-b1bc-47ec-ad4c-863ff834c5d8" />

## Codecoverage chart

### Backend

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/6a855d13-6d48-465b-b50c-c8d3216c8ad3" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/a0d5f2a4-3538-4edd-950f-b49d40aaff74" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/d9b21a76-a2c9-4db3-a2cf-f1881c6ac8f9" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/b76ab3a3-86c9-4bee-9980-6e418c18ec16" />

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/e67f7d77-b558-4735-8cd5-f54d9574ece4" />

### Frontend Web

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/1a72f47e-52ef-4242-8c4b-b20996fa37ec" />


### Frontend Móvil

<img width="1500" alt="image" src="https://github.com/user-attachments/assets/7127123a-869d-4344-9dd2-03c277831703" />


## Retrospectiva

[Estrella de mar](https://miro.com/app/board/uXjVI_SuCwI=/)

<img width="1500" alt="Captura de pantalla 2025-04-26 a la(s) 5 12 31 p m" src="https://github.com/user-attachments/assets/f857090d-4995-45d9-be04-619ae268799b" />


# Historias de usuario detalladas del Sprint 3

[Detalle de las historias de usuario del Spint 3](https://uniandes-team-qxwnfgzj.atlassian.net/issues/PFM-134?jql=project%20%3D%20PFM%20AND%20sprint%20%3D%2043%20AND%20type%20%3D%20Story%20ORDER%20BY%20status%20ASC%2C%20summary%20ASC)

# Tablero del Proyecto

[Tablero](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2?assignee=712020%3A299ee6b1-6d0b-4da0-a4aa-db78c18d7f4b)
