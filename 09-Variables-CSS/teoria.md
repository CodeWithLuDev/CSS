# 09 - Variables en CSS

## Teoría

Las variables CSS (también conocidas como propiedades personalizadas) permiten almacenar valores reutilizables en un proyecto, facilitando la consistencia, el mantenimiento y la escalabilidad del código CSS. Se definen con una sintaxis que comienza con -- y se usan con la función var(). Las variables suelen declararse en el ámbito raíz (:root) para que sean accesibles globalmente, pero también pueden definirse en elementos específicos.

#### Características principales:

- **Alcance (Scope)**: Las variables tienen un ámbito (global o local). Las definidas en `:root` son globales; las definidas en un selector específico son locales.
- **Reutilización**: Permiten centralizar valores como colores, tamaños o espaciados, reduciendo repetición.
- **Dinamismo**: Pueden modificarse dinámicamente con JavaScript o en diferentes contextos (ej. temas claros/oscuros).
- **Herencia**: Las variables heredan su valor del elemento padre si no están definidas localmente.

#### Sintaxis:

- Definir: `--nombre-variable: valor`;
- Usar: `var(--nombre-variable, valor-por-defecto)`;

#### Propiedades 

- **Definición**: En `:root` o un selector específico.
- **Uso con** `var()`: Referencia la variable en cualquier propiedad CSS.
- **Valor por defecto**: Si la variable no está definida, se usa el valor por defecto especificado en `var()`.

```css
:root {
  --primary-color: #3498db;
  --padding-base: 16px;
}

.button {
  background-color: var(--primary-color);
  padding: var(--padding-base);
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: var(--primary-color, #2980b9); /* Valor por defecto si --primary-color no existe */
}

/* Cambiar variable en un contexto local */
.dark-theme {
  --primary-color: #2c3e50; /* Sobreescribe el valor para este ámbito */
}
```

#### Ventajas:

- Fácil cambio de temas (ej. claro/oscuro).
- Reducción de código repetitivo.
- Mayor legibilidad y mantenimiento.

#### Casos de uso:

- Definir paletas de colores, tamaños de fuente, márgenes, etc.
- Cambios dinámicos con JavaScript: `element.style.setProperty('--primary-color', '#ff0000')`;
--- 

## Ejercicio Práctico
Vincula los archivos index.html y estilos.css que se encuentran en la misma carpeta y añade las propiedades vistas en la sección anterior.