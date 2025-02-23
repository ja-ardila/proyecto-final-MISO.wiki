# Escenario de concurrencia:

El sistema tiene la capacidad de procesar 100 pedidos por minuto bajo condiciones normales y escalar hasta 400 pedidos por minuto en momentos de alta demanda, garantizando tiempos de respuesta menores a 2 segundos.

![image](https://github.com/user-attachments/assets/d82c08bd-d609-4a4d-963f-207e990a4df0)

# Modelo de concurrencia

![image](https://github.com/user-attachments/assets/e10348c5-a6e4-4eaf-bc46-f484c7995415)


# Estilo
En esta vista se puede apreciar el estilo de microservicios, cada uno de estos microservicios será desplegado en un contenedor de Google Cloud Run. Estos contenedores serán desplegados en la region _us-central1_ de Google Cloud Platform.

Google Cloud Run brinda varias ventajas como poder desplegar componentes con imágenes de Docker previamente alojadas en Artifact, esto hace más sencillo el despliegue de los componentes. Adicional también brinda autoescalamiento para poder cumplir con exigentes cargas de trabajo en la aplicación. 

Este estilo va permite usar buenas prácticas de desarrollo de software y DevOps dado la facilidad de despliegue para hacer pequeños cambios continuos, e incrementales, que no afectan la experiencia de uso de la aplicación.  

# Tácticas

* Táctica de Introducir concurrencia que permite ejecutar varios procesos en paralelo lo que permite mantener estable la plataforma ante aumento de tráfico temporal.
* Para favorecer la latencia y soportar grandes cargas de trabajo se utilizará la táctica de escalamiento horizontal. 

# Patrones

## Patrón GRASP:

### Alta cohesión: 
Se busca que las operaciones que provee un objeto estén altamente relacionadas entre si. Se favorece la facilidad de mantenimiento del software, su reutilización y el bajo acoplamiento. Por ejemplo, el componente Gestor de productos tienen tareas claras y bien definidas relacionadas entre si.

### Bajo acoplamiento: 
Se busca minimizar la dependencia entre objetos para facilitar el mantenimiento, reuso y eficiencia de los objetos. Por ejemplo, el componente Api Gateway se comunica con el Registro por medio de mensajeria.
