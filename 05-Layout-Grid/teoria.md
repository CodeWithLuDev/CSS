# 05 - Layout con Grid

## Teoría

CSS Grid Layout es un sistema de diseño bidimensional en CSS que permite crear estructuras de cuadrícula flexibles y complejas para organizar elementos en una página web. A diferencia de otros métodos como Flexbox (que es unidimensional), Grid trabaja en dos dimensiones: filas y columnas simultáneamente.

#### Conceptos Importantes

- **Contenedor de Cuadrícula (Grid Container)**: Es el elemento padre al que se aplica `display: grid` o `display: inline-grid`. Define el contexto de la cuadrícula.
- **Ítems de Cuadrícula (Grid Items)**: Son los hijos directos del contenedor. Cada ítem se coloca en una o más celdas de la cuadrícula.
- **Líneas de Cuadrícula (Grid Lines)**: Líneas horizontales y verticales que delimitan las filas y columnas. Se numeran empezando por 1 (o -1 para el final).
- **Tracks (Pistas)**: Las filas y columnas individuales. Su tamaño se define explícitamente o se calcula automáticamente.
- **Áreas de Cuadrícula (Grid Areas)**: Regiones nombradas que abarcan múltiples celdas, útiles para posicionar elementos en zonas específicas (ej. header, sidebar).
- **Ejes**: Eje de fila (row axis) y eje de columna (column axis). Similar a Flexbox, pero bidimensional.
- **Flujo Implícito vs. Explícito**: Los ítems se colocan automáticamente (implícito) o manualmente con propiedades como `grid-column` y `grid-row` (explícito).

#### Propiedades Principales

- `display`: Activa el modo grid en el contenedor. Valores: `grid` o `inline-grid`.
    - Ejemplo:
        ```css
        display: grid;
        ```
- `grid-template-columns`: Define el número y tamaño de columnas. Usa unidades como px, fr (fracciones), auto.
    - Ejemplo: 
        ```css
        grid-template-columns: 1fr 2fr;
        ```
- `grid-template-rows`: Define el número y tamaño de filas. Similar a columns.
    - Ejemplo:
        ```css
        grid-template-rows: 100px auto;
        ```
- `gap (o row-gap, column-gap)`: Espacio entre filas y columnas. Reemplaza al obsoleto `grid-gap`.
    - Ejemplo:
        ```css
        gap: 10px 20px;
        ```
- `justify-items`: Alinea ítems horizontalmente dentro de sus celdas (start, end, center, stretch).
    - Ejemplo:
        ```css
        justify-items: center;
        ```
- `align-items`: Alinea ítems verticalmente dentro de sus celdas (start, end, center, stretch).
    - Ejemplo:
        ```css
        align-items: start;
        ```
- `justify-content`: Alinea el contenido de la cuadrícula horizontalmente cuando hay espacio extra.
    - Ejemplo:
        ```css
        justify-content: space-between;
        ```
- `align-content`: Alinea el contenido de la cuadrícula verticalmente cuando hay espacio extra.
    - Ejemplo:
        ```css
        align-content: center;
        ```
- `grid-column` / `grid-row`: Posiciona un ítem explícitamente (para ítems individuales).
    - Ejemplo:
        ```css
        grid-column: 1 / 3;
        ```
- `grid-auto-flow`: Controla el flujo automático de ítems (row, column, dense).
    - Ejemplo:
        ```css
        grid-auto-flow: dense;
        ```


--- 

## Ejercicio Práctico
Vincula los archivos index.html y styles.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.