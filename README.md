# Juegos para invitados · Boda de José & Valentina 💍

App web de un solo archivo (`index.html`): **Ruleta de Memes (Photo Challenge)** y **Misión Secreta**.
No necesita backend, ni build, ni internet para funcionar una vez cargada (el confeti y los íconos van incluidos; solo las tipografías vienen de Google Fonts y tienen respaldo local).

## Personalizar

Abre `index.html` y busca la sección `<script>`. Todo lo editable está arriba:

| Qué | Dónde |
| --- | --- |
| Nombres de los novios, título, subtítulo, hashtag, sonido | `CONFIG` |
| Los 10 memes (texto de la ruleta, instrucciones, ilustración) | `MEMES_DATA` |
| Fotos originales de los memes | guárdalas en `img/` con el nombre del id (`img/drake.jpg`, `img/kermit.png`…; ver `img/LEEME.txt`). Se cargan solas; si falta una, se ve la ilustración |
| Las 30 misiones | `MISSIONS_DATA` |
| Colores | variables CSS en `:root` (al inicio del `<style>`) |

Enlaces directos a cada pestaña (útiles para un QR por mesa):
- `https://kgarcia.github.io/wedding-missions/#memes`
- `https://kgarcia.github.io/wedding-missions/#mision`

## Publicar en GitHub Pages (sin usar la terminal)

1. Entra a github.com (crea una cuenta gratis si no tienes) → botón **New** (repositorio nuevo).
2. Nombre: `boda-jose-valentina` · **Public** → **Create repository**.
3. En la página del repo vacío, haz clic en **uploading an existing file**.
4. Arrastra **todo el contenido** de esta carpeta: `index.html`, `qr.html`, `README.md` y la carpeta `img` completa → **Commit changes**.
5. Ve a **Settings → Pages** → en *Source* elige **Deploy from a branch** → rama **main**, carpeta **/ (root)** → **Save**.
6. Espera 1–2 minutos. Tu app queda en: `https://kgarcia.github.io/wedding-missions/`

## Código QR

- **Tarjetas para las mesas:** abre `https://kgarcia.github.io/wedding-missions/qr.html`, revisa el enlace, elige 1, 2, 4 o 6 tarjetas y toca **Imprimir / PDF**. El QR se genera solo con la dirección de la app.
- **Dentro de la app:** al final hay un botón **Compartir la app (QR)** para que un invitado le muestre el código a otro.
- Abre el QR desde la URL de GitHub (no desde el archivo en tu computador), si no el código apuntará a tu disco.

## Probar antes de publicar

Abre `index.html` con doble clic en tu navegador. Todo funciona igual, salvo que el QR apuntará al archivo local.

## Datos guardados

Todo queda en el teléfono de cada invitado (`localStorage`): retos de memes completados, misión aceptada y misiones cumplidas. El enlace "Reiniciar mi progreso" del pie borra todo.
