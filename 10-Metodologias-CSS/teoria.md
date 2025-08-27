# 10 - Metodologías CSS

## Teoría

Las metodologías CSS son enfoques estructurados para organizar y escribir código CSS, mejorando la escalabilidad, mantenibilidad y colaboración en proyectos grandes. Algunas metodologías populares son BEM, SMACSS, OOCSS, y Atomic CSS. Cada una tiene reglas específicas para nombrar clases, estructurar archivos y gestionar estilos.

#### Metodologías principales:

1. **BEM (Block, Element, Modifier)**:
    - **Bloque**: Componente independiente (ej. `.button`).
    - **Elemento**: Parte del bloque (ej. `.button__icon`).
    - **Modificador**: Variante del bloque o elemento (ej. `.button--primary`).
    - **Ventaja**: Nombres claros y predecibles, evita conflictos de especificidad.
    - **Ejemplo**: 
        ```css
        /* css */
        .button {
            padding: 10px 20px;
            background-color: #3498db;
        }
        .button__icon {
            margin-right: 5px;
        }
        .button--disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }
        ```
        ```html
        <!-- html -->
        <button class="button button--disabled">
            <span class="button__icon">🔍</span> Botón
        </button>
        ```
2. **SMACSS (Scalable and Modular Architecture for CSS)**:
    - **Divide el CSS en categorías**: Base, Layout, Module, State, Theme.
    - **Base**: Estilos globales (ej. reset, tipografía).
    - **Layout**: Estructura de la página (ej. grid, contenedores).
    - **Module**: Componentes reutilizables (ej. botones, tarjetas).
    - **State**: Estados dinámicos (ej. `.is-active`).
    - **Theme**: Estilos de temas (ej. colores).
    - **Ejemplo**
        ```css
        /* Base */
        body {
            font-family: Arial, sans-serif;
        }
        /* Layout */
        .l-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
        }
        /* Module */
        .m-card {
            padding: var(--padding-base);
        }
        /* State */
        .is-hidden {
            display: none;
        }
        ```

3. **OOCSS (Object-Oriented CSS)**:
    - Promueve la reutilización mediante la separación de estructura y apariencia.
    - Usa clases genéricas para componentes (ej. .box) y modificadores (ej. .box--large).
    - **Ejemplo**
        ```css
        .box {
            border: 1px solid #ccc;
            padding: 10px;
        }
        .box--large {
            padding: 20px;
        }
        ```

4. **Atomic CSS**:
    - Usa clases específicas para propiedades individuales (ej. .mt-10 para margin-top: 10px).
    - Popular en frameworks como Tailwind CSS.
    - **Ejemplo**
        ```html
        <div class="bg-blue-500 text-white p-4 rounded">Contenido</div>
        ```

#### Ventajas de las metodologías:

- Organización clara del código.
- Reducción de conflictos de especificidad.
- Facilidad para escalar y mantener proyectos grandes.

#### Cuándo usar cada una:

- **BEM**: Proyectos con muchos componentes reutilizables.
- **SMACSS**: Proyectos grandes con equipos colaborativos.
- **OOCSS**: Cuando buscas máxima reutilización.
- **Atomic CSS**: Proyectos rápidos con frameworks como Tailwind.
