# Web de Mugarra Triatloi Taldea

Esta carpeta contiene la web completa del club, lista para subir a GitHub y publicar con Cloudflare Pages.

- `index.html` — la página entera (todo el sitio está en este único archivo).
- `assets/` — fotos de ropa, galería y logos de patrocinadores.

## Antes de publicar: activar el envío automático del formulario de "Únete"

Esta web necesita que configures un envío automático de correo, porque una web así (sin servidor propio) no puede enviar emails por sí misma.

1. Ve a https://formspree.io y crea una cuenta gratuita con el correo del club (mugarratriatloitaldea@gmail.com).
2. Crea un formulario nuevo. Te dará una URL parecida a `https://formspree.io/f/abcdwxyz`.
3. Abre `index.html`, busca el texto `CONFIGURAR_FORMSPREE` (Ctrl+F) y sustitúyelo por esa URL, entre comillas, por ejemplo:
   ```
   var JOIN_FORM_ENDPOINT = 'https://formspree.io/f/abcdwxyz';
   ```
4. Guarda el archivo (si lo editas directamente en GitHub, pulsa "Commit changes").
5. Rellena el formulario de la web una vez, de prueba. Formspree enviará un correo de confirmación al correo del club la primera vez: hay que pulsar el enlace de ese correo para activar el envío.

Hasta que hagas esto, el formulario sigue funcionando de forma alternativa: al enviarlo, se abre el programa de correo de quien lo rellena con el mensaje ya escrito, pero esa persona tiene que darle a "enviar" ella misma.
