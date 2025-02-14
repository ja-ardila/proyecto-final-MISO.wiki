# Modelo de Informacion

![Trabajo_final-Informacion drawio](https://github.com/user-attachments/assets/ad4f646c-71c8-45f0-b9dd-a0ec55e37dce)

## Modelo de Dominio

![Trabajo_final-Dominio drawio (1)](https://github.com/user-attachments/assets/b40e2f1f-bdd4-4b94-8d25-d15cefb0e417)



# Estilo

Arquitectura de microservicios: El sistema está dividido en múltiples componentes independientes (por ejemplo, "Gestor de Productos", "Gestor de Ventas", "Gestor de Fabricantes"), cada uno con una responsabilidad específica.

Estos componentes se comunican entre sí a través de una API Gateway, que actúa como punto de entrada centralizado para las solicitudes.

La persistencia de datos también está separada en diferentes bases de datos (por ejemplo, "BBDD Usuarios", "BBDD Productos", "BBDD Ventas").

# Tácticas

## Tácticas para facilitar la modificación

### Reducir acoplamiento: 
Los componentes son diseñados para que la dependencia con otros componentes sea mínima o nula. A menor acoplamiento es más probable que un cambio no afecte a otros módulos.

### Incrementar cohesión: 
Los componentes son diseñados para realizar una tarea específica y bien definida. A mayor cohesión es más probable que un cambio no afecte a otros módulos.

### Reducir el tamaño de los módulos: 
Los componentes son diseñados con tareas puntuales y pequeñas para reducir su tamaño. Pequeños módulos más cohesivos son más fáciles de modificar.


# Patrones

## Patrón SOLID:

### Única responsabilidad:
Cada componente tiene una labor sobre solo una parte de la aplicación. Por ejemplo el "Gestor de Clientes" tiene la responsabilidad de administrar las funciones propias de un cliente en la aplicación.

## Patrón GOF:

### Facade:
Se ofrece un solo punto de contacto para acceder a los microservicios, en este caso un API Gateway.

## Patrón GRASP:

### Alta cohesión: 
Se busca que las operaciones que provee un objeto estén altamente relacionadas entre si. Se favorece la facilidad de mantenimiento del software, su reutilización y el bajo acoplamiento. Por ejemplo, el componente Gestor de productos tienen tareas claras y bien definidas relacionadas entre si.

### Bajo acoplamiento: 
Se busca minimizar la dependencia entre objetos para facilitar el mantenimiento, reuso y eficiencia de los objetos. Por ejemplo, el componente Api Gateway se comunica con el Registro por medio de mensajeria.