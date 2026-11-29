# Cosmética Natural

## Páginas Maquetadas / Estructura

- Inicio - index.html
- Productos - productos.html
- Filosofía - filosofia.html
- Contacto - contacto.html
- Ficha de producto - muestra.html

El menú principal permite acceder a Inicio, Productos, Filosofía y Contacto. Desde Inicio, el botón «Explorar fórmulas» conduce a la ficha de producto y el botón «Explorar» a la página de productos.

PET 4/
├── index.html
├── productos.html
├── filosofia.html
├── contacto.html
├── muestra.html
├── css/
|   ├── style.css
│   ├── style_filosofia.css
│   └── style_contacto.css
├── js/
│   └── funciones.js
├── img/
│   └── Imágenes e iconos (JPG, PNG y SVG)
└── README.md

En la carpeta css, se encuentran 3 hojas de estilo:
- style.css : estilos globales y del index
- style_filosofia : contiene los estilos de fisolofia.html, productos.html y muestra.html porque se reutilizaron las clases al tener estructuras similares.

El fichero funciones.js, es de uso exclusivo en este momento para dar funcionalidad al <nav> del header.


## Arquitectura

```mermaid
    flowchart TB
    WEB["CÓSMETICA NATURAL"] --> A["Inicio"] & B["Productos"] & C["Filosofía"] & D["Contacto"]
    A --> E["Ficha de producto"]
```

## Aclaraciones de contenido

#### Modal
Los botones en productos.html
(en el section "productosGridIconos")
y preguntas frecuentes en contacto.html (en el article "informacionPreguntas") se resolverán con modales con javascript.

#### Slide

En el inicio, habrá un slider que muestre diferentes imagenes (primer section con clase "slider"). 

#### Tabs

En la página muestras.html, habrá una navegación interna (Información del Producto | Nota del fabricante | Ingredientes | Consejos de uso) que muestre diferente información de acuerdo se vaya navegando.

