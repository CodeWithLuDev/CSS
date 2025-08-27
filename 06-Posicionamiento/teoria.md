# 06 - Posicionamiento

## Teoría

El posicionamiento en CSS controla cómo se coloca un elemento en relación con su posición normal en el flujo del documento, otros elementos o la ventana del navegador. La propiedad principal es position, que altera el comportamiento del elemento, sacándolo del flujo normal si es necesario. Esto es útil para superposiciones, menús fijos, tooltips o elementos que deben mantenerse visibles durante el scroll. A diferencia de Grid o Flexbox (que gestionan layouts en contenedores), el posicionamiento se enfoca en elementos individuales y su contexto de posicionamiento (el ancestro más cercano con posición no estática).

#### Conceptos Importantes

- **Flujo Normal**: Por defecto, los elementos siguen el orden del HTML (block o inline).
- **Contexto de Posicionamiento**: Para tipos como absolute, es el ancestro posicionado más cercano (con `position` no static).
- **Orden de Apilamiento (Stacking Order)**: Determina qué elemento se muestra encima de otros; controlado por `z-index`.
- **Tipos de Posicionamiento**:
    - **Static**: Posición por defecto; el elemento sigue el flujo normal, ignorando `top`, `left`, etc.
    - **Relative**: Posiciona el elemento relativo a su posición original en el flujo. No afecta a otros elementos.
    - **Absolute**: Saca el elemento del flujo y lo posiciona relativo al contenedor posicionado más cercano (o al body si no hay).
    - **Fixed**: Saca el elemento del flujo y lo fija relativo a la ventana del navegador (no se mueve con scroll).
    - **Sticky**: Combina relative y fixed; se comporta como relative hasta que alcanza un umbral (ej. top: 0), luego se fija.
- **Offsets**: Desplazamientos como `top`, `right`, `bottom`, `left` que ajustan la posición final.

#### Propiedades Principales

- `position`: Define el tipo de posicionamiento: static, relative, absolute, fixed, sticky.
    - Ejemplo:
        ```css
        position: absolute;
        ```
- `top`: Distancia desde el borde superior del contexto.
    - Ejemplo:
        ```css
        top: 10px;
        ```
- `right`: Distancia desde el borde derecho.
    - Ejemplo:
        ```css
        right: 0;
        ```
- `bottom`: Distancia desde el borde inferior.
    - Ejemplo: 
        ```css
        bottom: 20%;
        ```
- `left`: Distancia desde el borde izquierdo.
    - Ejemplo:
        ```css
        left: 50px;
        ```
- `z-index`: Controla el orden de apilamiento (números positivos o negativos; más alto = encima).
    - Ejemplo:
        ```css
        z-index: 10;
        ```
    
--- 

## Ejercicio Práctico
Vincula los archivos index.html y styles.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.