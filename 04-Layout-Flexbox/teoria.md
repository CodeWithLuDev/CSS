# 04 - Layout con Flexbox

## Teoría

**Flexbox** es un sistema de layout unidimensional en CSS diseñado para distribuir espacio, alinear elementos y crear diseños responsivos. Es ideal para organizar elementos en una sola dirección (filas o columnas), como barras de navegación, formularios o galerías.

### Conceptos Clave
- **Flex Container**: Elemento padre con `display: flex` o `display: inline-flex`.
- **Flex Items**: Hijos directos del contenedor, que se organizan según las propiedades de Flexbox.
- **Main Axis**: Eje principal (horizontal por defecto, cambia con `flex-direction`).
- **Cross Axis**: Eje perpendicular al principal (vertical por defecto).

### Propiedades del Contenedor
- **`flex-direction`**: Define la dirección del eje principal.
    - Valores: `row` (horizontal, izquierda a derecha), `column` (vertical), `row-reverse`, `column-reverse`.
    - Ejemplo:
        ```css
        flex-direction: column;
        ```
- **`justify-content`**: Distribuye los ítems en el eje principal.
    - Valores: `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly`.
    - Ejemplo:
        ```css
        justify-content: space-between;
        ```
- **`align-items`**: Alinea los ítems en el eje cruzado.
    - Valores: `flex-start`, `flex-end`, `center`, `stretch`, `baseline`.
    - Ejemplo:
        ```css
        align-items: center;
        ```
- **`flex-wrap`**: Controla si los ítems se envuelven en varias líneas.
    - Valores: `nowrap` (una línea), `wrap` (múltiples líneas), `wrap-reverse`.
    - Ejemplo: 
        ```css
        flex-wrap: wrap;
        ```
- **`gap`**: Espacio entre ítems (filas y columnas).
    - Ejemplo:
        ```css
        gap: 20px;
        ```
- **`align-content`**: Alinea líneas en el eje cruzado cuando hay `flex-wrap: wrap`.
    - Valores: Similar a `justify-content`.
    - Ejemplo: 
        ```css
        align-content: space-around;
        ```

### Propiedades de los Ítems
- **`flex-grow`**: Define cuánto crece un ítem respecto a los demás (valor numérico).
    - Ejemplo:
        ```css
        flex-grow: 1; (crece para llenar el espacio disponible).
        ```
- **`flex-shrink`**: Define cuánto se encoge un ítem (valor numérico).
    - Ejemplo:
        ```css
        flex-shrink: 0;` (no se encoge)
        ```
- **`flex-basis`**: Tamaño inicial del ítem antes de crecer o encogerse.
    - Ejemplo:
        ```css
        flex-basis: 200px;
        ```
- **`flex`**: Atajo para `flex-grow`, `flex-shrink`, `flex-basis`.
    - Ejemplo:
        ```css
        flex: 1 0 200px;
        ```
- **`align-self`**: Alineación individual en el eje cruzado.
    - Ejemplo:
        ```css
        align-self: flex-end;
        ```
- **`order`**: Cambia el orden visual de los ítems.
    - Ejemplo: 
        ```css
        order: 2; (mueve el ítem al segundo lugar).
        ```


--- 

## Ejercicio Práctico
Vincula los archivos index.html y styles.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.