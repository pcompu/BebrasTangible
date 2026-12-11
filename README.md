# Bebras Tangible: desafíos y audios accesibles

Recurso de Ceibal (Pensamiento Computacional) para que estudiantes ciegos y de baja visión, y sus docentes, accedan a la información y a los audios de Bebras Tangible. Se maneja solo con el teclado y con lector de pantalla, y sigue el Protocolo de Accesibilidad Web de Ceibal (2024).

## Cómo se usa

- Al abrir, el cursor queda en el título «Bebras Tangible» y se escuchan las instrucciones.
- Flechas arriba y abajo: moverse por el menú. Enter: entrar. Escape: salir.
- En los audios: barra espaciadora para detener o reproducir; flechas izquierda y derecha para retroceder o avanzar.
- En los textos: tecla A para ampliar y M para mayúsculas.

## Contenido

- `index.html`: la página completa (estilos y código incluidos).
- `audios/`: audios de los desafíos, de la voz guía (`voz/`) y de las lecturas (`lectura/`), con la voz de Casilda Escudero.
- `audios/voz-imagenes.js`: voces de los botones de imágenes.
- `media/`: imágenes de Dai, de las fichas y de los tableros.

## Publicar con GitHub Pages

1. En el repositorio: **Settings → Pages**.
2. En «Source» elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guardá.
3. En unos minutos queda en `https://<usuario>.github.io/<repositorio>/`.

Para embeberlo en otra página:

```html
<iframe src="https://<usuario>.github.io/<repositorio>/" title="Bebras Tangible" width="100%" height="900" allow="autoplay; fullscreen"></iframe>
```

Los audios tienen que abrirse desde un servidor (GitHub Pages o similar): al abrir `index.html` con doble clic, algunos navegadores no los reproducen.
