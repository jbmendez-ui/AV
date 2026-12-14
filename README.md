# AVORA · Lifestyle, Places & Experiences

Plataforma web editorial desarrollada con **HTML5 semántico**, **CSS3 personalizado** y **Bootstrap 5.3**, basada en la maquetación funcional de 7 vistas del proyecto **AVORA**.

## Vista general del proyecto

**AVORA** reúne restaurantes de autor, cafeterías de especialidad, catas de vino, hoteles boutique, galerías de arte y experiencias curadas en un solo entorno digital con una identidad estética cálida y minimalista (**beige, blanco, negro y tonos café**).

## Estructura del repositorio

```text
AVORA-Platform/
├── index.html          # 1. Home: Hero principal, lugares destacados y colecciones
├── explore.html        # 2. Explore: 4 categorías principales con filtrado interactivo
├── experiences.html    # 3. Experiences: Actividades, talleres y modal de disponibilidad
├── collections.html    # 4. Collections: Selecciones temáticas (Wine Edit, After Hours, etc.)
├── search.html         # 5. Search: Buscador en tiempo real y filtros combinables
├── place-details.html  # 6. Place Details: Galería interactiva, horarios, precios y mapa
├── saved-places.html   # 7. Saved Places: Lista personal de favoritos persistente (localStorage)
├── css/
│   └── styles.css      # Paleta editorial, tipografía serif/sans y estilos de componentes
├── js/
│   └── app.js          # Catálogo de datos, gestión de favoritos, Popovers y Tooltips
└── README.md           # Documentación del proyecto para GitHub
```

## Componentes interactivos implementados (Bootstrap 5)

- **Tooltips (`data-bs-toggle="tooltip"`)**: Indicadores contextuales en botones de navegación, acciones de favoritos, enlaces a mapas y vistas previas de galería.
- **Popovers (`data-bs-toggle="popover"`)**: Tarjetas informativas desplegables con horarios, rangos de precio, notas del curador y detalles de experiencias sin saturar la interfaz.
- **Modales y Carruseles**: Vista ampliada de fotografías en *Place Details* y solicitud de disponibilidad en *Experiences*.
- **Persistencia en `localStorage`**: Los lugares guardados en favoritos se sincronizan automáticamente entre las 7 páginas y actualizan el contador del encabezado.

## Cómo ejecutar localmente

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en tu navegador web preferido (Chrome, Safari, Edge o Firefox). No requiere compilación ni servidor adicional.
