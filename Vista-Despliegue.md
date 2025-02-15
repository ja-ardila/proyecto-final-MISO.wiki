# Modelo de despliegue

![Diagrama de despliegue](https://github.com/user-attachments/assets/f3ae6c7c-a511-444d-9b62-25f98b0441c3)

## Estilo utilizado
En esta vista se puede apreciar el estilo de microservicios, cada uno de estos microservicios será desplegado en un contenedor de Google Cloud Run. Estos contenedores serán desplegados en la region _us-central1_ de Google Cloud Platform.

Google Cloud Run brinda varias ventajas como poder desplegar componentes con imágenes de Docker previamente alojadas en Artifact, esto hace más sencillo el despliegue de los componentes. Adicional también brinda autoescalamiento para poder cumplir con exigentes cargas de trabajo en la aplicación. 
