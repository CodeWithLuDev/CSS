# 02 - Selectores y Propiedades Basicas

## Teoría
#### Tipos de Selectores:

- **Elemento**: `p { }` - Selecciona todos los párrafos
- **Clase**: `.mi-clase { }` - Selecciona elementos con `class="mi-clase"`
- **ID**: `#mi-id { }` - Selecciona el elemento con `id="mi-id"`
- **Descendiente**: `div p { }` - Párrafos dentro de divs
- **Hijo directo**: `div > p { }` - Párrafos hijos directos de divs
- **Pseudo-clases**: `:hover`, `:focus`, `:first-child`

#### Propiedades básicas importantes:

- `color`, `background-color`
- `font-size`, `font-weight`, `font-family`
- `margin`, `padding`
- `width`, `height`
- `border`

#### Veamos cada una:
- `color`: Define el color del texto de un elemento. Se puede especificar con nombres de colores (ej. red), códigos hexadecimales (ej. `#FF0000`), RGB (ej. `rgb(255, 0, 0)`), etc.
  - Ejemplo:
    ```css
    color: blue;
    ```
- `background-color`: Establece el color de fondo de un elemento. También acepta nombres de colores, hexadecimales, RGB, etc.
  - Ejemplo:
      ```css
      background-color: #F0F0F0;
      ```
- `font-size`: Define el tamaño de la fuente del texto. Se puede especificar en píxeles (`px`), porcentajes (`%`), rems (`rem`), ems (`em`), etc.
  - Ejemplo: 
      ```css
      font-size: 16px;
      ```
- `font-weight`: Controla el grosor de la fuente. Los valores comunes son `normal`, `bold`, o numéricos (ej. `400`, `700`).
  - Ejemplo: 
    ```css
    font-weight: bold; 
    ``` 
- `font-family`: Especifica la fuente del texto. Se pueden listar varias fuentes como respaldo (fallback) si la primera no está disponible.
  - Ejemplo:
    ```css
    font-family: Arial, sans-serif; 
    ``` 

- `margin`: Define el espacio exterior alrededor de un elemento. Puede establecerse para todos los lados (`margin: 10px`) o individualmente (`margin-top`, `margin-right`, etc.).
  - Ejemplo:
    ```css
    margin: 20px;
    ```
- `padding`: Define el espacio interior entre el contenido de un elemento y su borde. Similar a `margin`, puede aplicarse globalmente o por lados.
  - Ejemplo:
    ```css
    padding: 15px;
    ```
- `width`: Establece el ancho de un elemento. Se puede definir en píxeles, porcentajes, unidades relativas (`vw`, `rem`), etc.
  - Ejemplo:
    ```css
    width: 100%;
    ```
- `height`: Define la altura de un elemento. También acepta unidades como píxeles, porcentajes, etc.
  - Ejemplo:
    ```css
    height: 200px;
    ```
- `border`: Especifica el estilo, ancho y color del borde de un elemento. Puede definirse globalmente (`border: 1px solid black;`) o por propiedades específicas (`border-width`, `border-style`, `border-color`).
  - Ejemplo:
    ```css
    border: 2px dashed #000;
    ```

--- 

## Ejercicio Práctico
Vincula los archivos index.html y styles.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.