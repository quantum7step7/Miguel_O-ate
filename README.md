# Pagina Web Miguel Redisenada

Este proyecto es un redisenio del sitio anterior sobre el funcionamiento de la Web. El contenido se reorganizo para mejorar la lectura, la jerarquia visual, la navegacion y la adaptacion a celulares, tabletas y computadoras.

## Paginas del sitio

- `index.html`: explica que pasa cuando se escribe una URL.
- `pagina_2_solicitud_http.html`: explica la solicitud HTTP.
- `pagina_3_servidor.html`: explica el procesamiento en el servidor.
- `pagina_4_renderizado.html`: explica la respuesta y el renderizado HTML.
- `pagina_5_mini_pagina.html`: muestra un ejemplo final de mini pagina HTML.

## Framework utilizado

Se uso Bootstrap 5.3.3 desde CDN. Bootstrap es un framework de CSS y JavaScript que facilita crear sitios responsive mediante clases ya preparadas para navegacion, botones, columnas, tarjetas, formularios, tablas y componentes interactivos.

No se modifican archivos internos de Bootstrap. Los estilos propios estan separados en:

- `css/estilos.css`

## Componentes de Bootstrap usados

- Barra de navegacion responsive (`navbar`).
- Botones (`btn`, `btn-primary`, `btn-outline-primary`).
- Cards o paneles informativos (`card`).
- Grid y columnas (`container`, `row`, `col-lg-*`, `col-sm-*`).
- Alerts (`alert`).
- Badges (`badge`).
- Formularios (`form-control`, `form-select`, `form-check`).
- Tabla responsive (`table`, `table-responsive`).
- Tooltip, acordeon y modal.

## Accesibilidad aplicada

- Textos alternativos en imagenes.
- Contraste claro entre fondo y texto.
- Orden logico de navegacion.
- Estados visibles de foco en enlaces, botones y campos.
- Uso de etiquetas semanticas como `header`, `nav`, `main`, `section`, `article` y `footer`.

## Como ejecutar el proyecto

Desde la carpeta del proyecto se puede levantar un servidor local con:

```bash
python -m http.server 8000
```

Despues se abre en el navegador:

```text
http://localhost:8000/
```
