# 07 - Responsive Design

## Teoría

El **Responsive Design** permite que un sitio web se adapte a diferentes dispositivos (móviles, tablets, desktops) para ofrecer una experiencia consistente y funcional. Se basa en técnicas que ajustan el diseño según el tamaño de pantalla, la orientación o las capacidades del dispositivo.

### Conceptos Clave
- **Mobile First**: Diseña primero para pantallas pequeñas (estilos base) y luego añade modificaciones para pantallas más grandes usando media queries con `min-width`. Esto mejora el rendimiento y la simplicidad.
- **Media Queries**: Reglas CSS que aplican estilos según condiciones como el ancho de pantalla, orientación o resolución.
    - Ejemplo:
        ```css
        @media (min-width: 768px) { ... }
        ```
- **Viewport**: Configura la ventana gráfica para que los dispositivos móviles rendericen el sitio correctamente.
  - Metaetiqueta: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- **Unidades Flexibles**: Usa unidades como:
  - `rem`/`em`: Relativas a la fuente base o del elemento padre, ideales para tipografía y espaciados.
  - `vw`/`vh`: Porcentajes del ancho/alto de la ventana, útiles para layouts dinámicos.
  - `%`: Relativo al contenedor padre.
  - `clamp()`: Combina valores mínimos, preferidos y máximos para escalabilidad (ej. `font-size: clamp(16px, 2vw, 18px);`).

### Técnicas Responsivas
- **Flexbox y Grid**:
  - Flexbox: Cambia `flex-direction` o `flex-wrap` para layouts adaptables.
  - Grid: Ajusta `grid-template-columns` según el tamaño de pantalla.
- **Imágenes Responsivas**:
  - Usa `max-width: 100%` para que las imágenes no desborden su contenedor.
  - Usa `srcset` y `sizes` para cargar imágenes optimizadas según el dispositivo.
  - Ejemplo: `<img src="small.jpg" srcset="large.jpg 1024w" sizes="(min-width: 768px) 50vw, 100vw">`
- **Tipografía Escalable**:
  - Usa `rem`/`em` o `clamp()` para tamaños de fuente que se ajusten al contexto.
  - Ejemplo: `font-size: clamp(1rem, 2.5vw, 1.2rem);`
- **Navegación Adaptable**:
  - En móviles, usa menús hamburguesa (ocultos con `display: none` y toggled con JavaScript).
  - En desktop, muestra menús completos con Flexbox o Grid.
