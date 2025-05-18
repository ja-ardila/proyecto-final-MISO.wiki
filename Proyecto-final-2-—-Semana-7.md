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

[Pruebas E2E](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/EZaiSE4zgttIpROY1BfJExMBVIHm-0EU1PCCKAva1PHqMg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=jXD7EE)

[Pruebas de carga](https://uniandes-my.sharepoint.com/:v:/g/personal/m_colorado_uniandes_edu_co/EWDmXzTdhVdJnVePmArPtTkBsdjUz4eC5P7piqG9frgH6Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8FpBhx)

[Documentación Postman](https://documenter.getpostman.com/view/30380766/2sB2cPjkEd)

[Pruebas de accesibilidad web](https://github.com/ja-ardila/proyecto-final-MISO/wiki/Pruebas-de-accesibilidad-web)

[Archivo pruebas rendimiento Lighthouse](https://github.com/user-attachments/files/20275106/localhost_4200-20250518T163703.json)


***

# Evidencias de cierre sprint

## Burndown chart

[Gráfica](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2/reports/burndown-chart?sprint=43&estimate=field_customfield_10036)

<img width="1615" alt="image" src="https://github.com/user-attachments/assets/5d927cf9-f778-4e7b-9a7d-1067985f607a" />

## Velocity chart

<img width="1285" alt="Captura de pantalla 2025-05-15 a la(s) 6 55 16 p m" src="https://github.com/user-attachments/assets/5d7b41e7-2cc6-442b-927c-531715eb717c" />

## Value chart

<img width="1284" alt="Captura de pantalla 2025-05-15 a la(s) 6 58 20 p m" src="https://github.com/user-attachments/assets/7e1b9e8e-6def-4731-83cd-8c1cd7c31301" />

## Releaseburndown chart 

<img width="1285" alt="Captura de pantalla 2025-05-15 a la(s) 6 59 21 p m" src="https://github.com/user-attachments/assets/f31c8170-8866-4dd8-89d9-4ad2b281a63a" />

## Codecoverage chart

### Backend

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/268f6b7f-b413-413e-b585-61a103e0db04" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/450d95b3-dd83-4981-9aaa-63aa5186a7ce" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ef20b3d3-1c40-416f-b653-99f532f3c8a5" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a63330ad-0f56-409a-b1fb-bd1d53846f3f" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/3e5efb65-f317-4325-8723-28285a3bc06f" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/d8b9ce6a-31a1-40e7-b6ee-b2f53777ebb1" />

### Frontend Web

<img width="1916" alt="image" src="https://github.com/user-attachments/assets/8d8449d5-20f7-4443-9ff9-886c226edf3f" />

### Frontend Móvil

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d8baecf2-487c-489a-a914-45564484c65a" />

## Retrospectiva

[Estrella de mar](https://miro.com/app/board/uXjVI0ojSB8=/)

<img width="1171" alt="image" src="https://github.com/user-attachments/assets/d080c683-c0ba-4301-8c7e-cba69683e042" />


# Documentación del producto final

## Documentación técnica del producto

[Documentación Técnica de proyecto CCP](https://github.com/user-attachments/files/20235608/Documentacion.Tecnica.de.proyecto.CCP.pdf)

## Instructivo de usuario para el uso del producto

[Guia de usuario web](https://github.com/user-attachments/files/20275063/Guia.de.usuario.web.pdf)

[Guia de usuario movil-clientes](https://github.com/user-attachments/files/20275061/Guia.de.usuario.movil-clientes.pdf)

[Guia de usuario movil-vendedores](https://github.com/user-attachments/files/20275062/Guia.de.usuario.movil-vendedores.pdf)


# Tablero del Proyecto

[Tablero](https://uniandes-team-qxwnfgzj.atlassian.net/jira/software/c/projects/PFM/boards/2)
