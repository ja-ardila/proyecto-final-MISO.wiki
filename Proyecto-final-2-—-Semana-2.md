# Evidencias de avance DevOps

## Commits / pullrequest

* [Commits Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/commits/main/)

* [Commits Frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/commits/main/)

* [Commits Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/commits/main/)

***

* [Pullrequest Backend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-backend/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/pulls?q=is%3Apr+is%3Aclosed)

* [Pullrequest Móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/pulls?q=is%3Apr+is%3Aclosed)


***

## Flujo de trabajo y estrategia de versionamiento

En el proyecto se utilizará gitflow:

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

[Pipeline pruebas unitarias frontend](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-web/actions/workflows/test-coverage.yml)

[Pipeline pruebas unitarias móvil](https://github.com/MISO-GRUPO19/proyecto-final-MISO-frontend-movil/actions/workflows/test-coverage.yml)

[Documentación Postman](https://documenter.getpostman.com/view/30380766/2sB2cPjkEd)

***

# Evidencias de cierre sprint

## Burndown chart

[Gráfica](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2/reports/burndown-chart?sprint=41&estimate=field_customfield_10036)



## Velocity chart

<img width="1423" alt="image" src="https://github.com/user-attachments/assets/3c932d29-098a-4ec0-8f73-1f4d78392471" />

## Value chart

<img width="993" alt="image" src="https://github.com/user-attachments/assets/eb8f9734-b475-4c9e-a892-8a6503398bad" />

## Releaseburndown chart 

<img width="1169" alt="image" src="https://github.com/user-attachments/assets/f875ebfe-d22f-47a8-a4aa-3f2ec2d2df08" />

## Codecoverage chart

### Backend

<img width="821" alt="image" src="https://github.com/user-attachments/assets/75b565f7-e36a-4126-b3b9-35a1a36d9a82" />

<img width="866" alt="image" src="https://github.com/user-attachments/assets/90d65ccb-c49e-4486-8fbf-10ad7c03491d" />

<img width="842" alt="image" src="https://github.com/user-attachments/assets/20404f94-4738-4193-8131-824508903cb8" />

### Frontend

<img width="1915" alt="image" src="https://github.com/user-attachments/assets/4ec90c0e-14ba-4c2f-bfe2-fc6a7c17f6a0" />

## Retrospectiva

# Historias de usuario detalladas del Sprint 2

[Detalle de las historias de usuario del Spint 2](https://uniandes-team-qxwnfgzj.atlassian.net/issues/PFM-136?jql=project%20%3D%20PFM%20AND%20sprint%20%3D%2042%20ORDER%20BY%20status%20ASC%2C%20summary%20ASC)

# Tablero del Proyecto

[Tablero](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2?assignee=712020%3A299ee6b1-6d0b-4da0-a4aa-db78c18d7f4b)
