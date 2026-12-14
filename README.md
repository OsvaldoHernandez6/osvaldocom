# Osvaldo Hernández Ortiz — Sitio personal

Sitio personal de **Osvaldo Hernández Ortiz**, especialista en Marketing Digital, Social Media y Performance.

CV online. HTML, CSS y JavaScript puro en `index.html`, sin frameworks ni proceso de build. Fuentes e imágenes locales en `fonts/` e `img/`.

## Características

- Bilingüe español / inglés (detecta el idioma del navegador).
- Modo claro y oscuro (respeta la preferencia del sistema).
- Botón "Descargar CV": imprime el sitio como un CV A4 de 2 páginas (Guardar como PDF).
- Herramientas de IA propias con capturas en `img/`.
- Accesible: navegación por teclado, contraste AA, respeta `prefers-reduced-motion`.
- Contacto directo por WhatsApp y correo, con mensaje prellenado según el idioma.

## Estructura

```
index.html   → todo el sitio
img/         → foto (osvaldo.webp / .jpg) y capturas de las herramientas
fonts/       → Inter Tight y JetBrains Mono (woff2)
```

## Publicar en GitHub Pages

1. Sube este repositorio a GitHub.
2. En el repositorio: **Settings → Pages**.
3. En **Source** elige `Deploy from a branch`, rama `main`, carpeta `/ (root)` y guarda.
4. En uno o dos minutos el sitio queda en `https://<tu-usuario>.github.io/<repositorio>/`.

> Si nombras el repositorio `<tu-usuario>.github.io`, el sitio queda en la raíz: `https://<tu-usuario>.github.io/`.

## Editar contenido

Todo el texto está en `index.html`. Cada frase existe dos veces: `data-l="es"` (español) y `data-l="en"` (inglés). Edita ambas versiones.

Correo y WhatsApp se configuran en las constantes `EMAIL` y `PHONE` al final del archivo (y en los `href` del HTML).
