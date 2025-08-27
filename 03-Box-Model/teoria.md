# 03 - Box Model

## Teoría

El Box Model es fundamental en CSS. Cada elemento es una caja rectangular compuesta por:

1. **Content**: El contenido real (texto, imágenes)
2. **Padding**: Espacio entre el contenido y el borde
3. **Border**: El borde de la caja
4. **Margin**: Espacio exterior, entre el borde y otros elementos

```
Margin
├── Border
    ├── Padding
        ├── Content
```
#### Propiedades importantes:

- `box-sizing: content-box` - El width y height solo incluyen el contenido. Padding y borde se suman al tamaño total, aumentando las dimensiones del elemento.
- `box-sizing: border-box` - El width y height incluyen contenido, padding y borde. El contenido se ajusta para que el tamaño total no exceda lo especificado.
- `margin: auto` - Centra elementos (solo algunos)
- Shorthand: `margin: top right bottom left` o `padding: vertical horizontal`

#### Ejemplo visual:
Supongamos un elemento con:

- width: 200px
- padding: 20px
- border: 5px

Con `box-sizing: content-box`:

- Tamaño total = 200px (contenido) + 20px (padding izquierdo) + 20px (padding derecho) + 5px (borde izquierdo) + 5px (borde derecho) = **250px**.
- El margen se añade adicionalmente al tamaño total.

Con `box-sizing: border-box`:

- Tamaño total = **200px** (contenido + padding + borde). El contenido se reduce para ajustarse dentro de los 200px.
- El margen sigue sumándose al tamaño total.

--- 

## Ejercicio Práctico
Vincula los archivos index.html y estilos.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.