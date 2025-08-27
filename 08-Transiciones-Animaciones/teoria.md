# 08 - Transiciones y Animaciones

## Teoría

Las **transiciones** y **animaciones** en CSS añaden interactividad y dinamismo a las interfaces web, mejorando la experiencia del usuario. Las transiciones cambian suavemente las propiedades CSS al modificarse, mientras que las animaciones permiten secuencias más complejas definidas por el desarrollador.

### Transiciones

Las transiciones controlan el cambio gradual de una propiedad CSS (como color o tamaño) cuando se modifica su valor, como en un evento `:hover`.

- **`transition`**: Atajo para definir la transición completa (propiedad, duración, función de tiempo, retraso).
    - Ejemplo: 
        ```css
        transition: background-color 0.3s ease 0.1s;
        ```
- **`transition-property`**: Especifica qué propiedades CSS se animarán (ej. `background-color`, `transform`, `all`).
    - Ejemplo: 
        ```css
        transition-property: opacity, width;
        ```
- **`transition-duration`**: Define la duración de la transición en segundos (`s`) o milisegundos (`ms`).
    - Ejemplo: 
        ```css
        transition-duration: 0.5s;
        ```
- **`transition-timing-function`**: Controla la aceleración de la transición (curva de animación). Valores comunes: `linear`, `ease`, `ease-in`, `ease-in-out`, `cubic-bezier()`.
    - Ejemplo: 
        ```css
        transition-timing-function: ease-out;
        ```
- **`transition-delay`**: Retrasa el inicio de la transición.
    - Ejemplo:
        ```css
        transition-delay: 0.2s;
        ```

### Animaciones

Las animaciones permiten secuencias personalizadas definidas mediante **@keyframes**, que especifican los estados de los elementos en diferentes puntos de la animación.

- `@keyframes`: Define los pasos de la animación con porcentajes o palabras clave (`from`, `to`).
    - Ejemplo:
        ```css
        @keyframes slide {
        0% { transform: translateX(0); }
        100% { transform: translateX(100px); }
        }
        ```
- `animation`: Atajo para configurar la animación (nombre, duración, función de tiempo, retraso, iteraciones, dirección, etc.).
    - Ejemplo: 
        ```css
        animation: slide 2s ease-in-out 0.5s infinite alternate;
        ```
- `animation-name`: Nombre de la animación definida en `@keyframes`.
    - Ejemplo: 
        ```css
        animation-name: slide;
        ```
- `animation-duration`: Duración de un ciclo de la animación.
    - Ejemplo: 
        ```css
        animation-duration: 1s;
        ```
- `animation-timing-function`: Similar a transition-timing-function, define la curva de animación.
- `animation-delay`: Retrasa el inicio de la animación.
- `animation-iteration-count`: Número de repeticiones (número o infinite).
    - Ejemplo: 
        ```css 
        animation-iteration-count: 3;
        ```
- `animation-direction`: Controla la dirección (ej. normal, reverse, alternate).
    - Ejemplo: 
        ```css 
        animation-direction: alternate;
        ```

--- 

## Ejercicio Práctico
Vincula los archivos index.html y styles.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.