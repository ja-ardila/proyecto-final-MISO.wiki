# Modelo de despliegue

![Diagrama de despliegue](https://github.com/user-attachments/assets/a9b42eb2-4e3a-4cbf-a507-ed890760f25d)


# Estilo
En esta vista se puede apreciar el estilo de microservicios, cada uno de estos microservicios será desplegado en un contenedor de Google Cloud Run. Estos contenedores serán desplegados en la region _us-central1_ de Google Cloud Platform.

Google Cloud Run brinda varias ventajas como poder desplegar componentes con imágenes de Docker previamente alojadas en Artifact, esto hace más sencillo el despliegue de los componentes. Adicional también brinda autoescalamiento para poder cumplir con exigentes cargas de trabajo en la aplicación. 

Este estilo va permite usar buenas prácticas de desarrollo de software y DevOps dado la facilidad de despliegue para hacer pequeños cambios continuos, e incrementales, que no afectan la experiencia de uso de la aplicación.  

# Tácticas

* Para el manejo de fallas y favorecer la disponibilidad se utilizará la táctica de retiro de la operación. 
* Para el manejo de errores y defectos se propondrá la táctica de manejo de excepciones que a su vez favorece la disponibilidad. 
* Para favorecer la latencia y soportar grandes cargas de trabajo se utilizará la táctica de escalamiento horizontal. 

# Patrones

* Nuestra arquitectura plantea el uso de una API Gateway que servirá como punto de acceso para los microservicios, por ende estamos usando el patrón fachada o facade. 

* Cada contenedor de Cloud Run tiene un conjunto de responsabilidades agrupadas según su afinidad o el tipo de información que maneja, en este caso se está usando el patrón de alta cohesión y responsabilidad única. 

* Cuando por altas de cargas de trabajo haya escalamiento horizontal de los contenedores de los diferentes microservicios desplegados en Cloud Run, cada contenedor solo tendra 1 microservicio desplegado. Esto garantiza que no haya indisponibilidad por falta de recursos.  

 
