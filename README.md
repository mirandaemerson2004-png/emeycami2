# 💍 Proyecto Aniversario: "365 Días Contigo"

Este proyecto web está diseñado especialmente para celebrar el 1er aniversario del **5 de Diciembre**, combinando una estética editorial de alto nivel con guiños interactivos pensados para una diseñadora web.

---

## 🚀 Cómo ver la página en tu computadora

1. Abre el explorador de archivos en la carpeta:
   `C:\Users\miran\.gemini\antigravity\scratch\aniversario-web`
2. Haz **doble clic en `index.html`**. Se abrirá de inmediato en tu navegador habitual (Chrome, Edge, Firefox, etc.).

---

## ✨ Características especiales incluidas

- **Contador en tiempo real:** Días, horas, minutos y segundos transcurridos desde que empezó su relación.
- **Los 4 Capítulos Clave:**
  - *Capítulo 01:* El match en Valorant (amigos, risas y el inicio de todo).
  - *Capítulo 02:* Santiago, las 3 horas buscando flores, su hora de colación y la confesión.
  - *Capítulo 03:* Los 4 días juntos y la valentía para pedirle ser novios.
  - *Capítulo 04:* Su apoyo incondicional en tu cumpleaños cuando tu mamá estuvo hospitalizada.
- **🎨 Easter Egg: "Modo Diseñadora" (en la barra superior):**
  - Al hacer clic, se activa una cuadrícula de diseño y aparecen comentarios CSS románticos en el código y en pantalla (¡le va a encantar este detalle!).
- **Design Tokens / Color Palette:** Una sección dedicada a los colores que definen su historia con códigos hexadecimales.
- **Carta Interactiva con Confeti:** Al pulsar el botón final, se despliega una carta emotiva con animación y lluvia de confeti en tonos rosa y vino.
- **Música de fondo:** Botón para reproducir/pausar una melodía suave de acompañamiento.

---

## 📸 Cómo cambiar las fotos por fotos reales de ustedes

1. Guarda tus fotos favoritas dentro de esta misma carpeta (`aniversario-web/`).
   Por ejemplo: `foto-valorant.jpg`, `foto-santiago.jpg`, `foto-novios.jpg`, `foto-apoyo.jpg`.
2. En `index.html`, busca cada capítulo (busca el comentario `<!-- Placeholder de imagen -->`) y reemplaza el bloque por:
   ```html
   <img src="foto-santiago.jpg" alt="Santiago" class="aspect-[4/3] w-full object-cover rounded-lg">
   ```
   *(Si necesitas ayuda, dime los nombres de tus archivos y yo mismo edito el código por ti).*

---

## 🎵 Cómo poner la canción "Perfect" de Ed Sheeran

La página ya está configurada para reproducir **"Perfect" de Ed Sheeran**. Para que suene en tu computadora y cuando la publiques en internet:

1. Consigue o descarga la canción en formato MP3.
2. Guárdala en la carpeta principal del proyecto:  
   `C:\Users\miran\.gemini\antigravity\scratch\aniversario-web\`
3. Renombra el archivo como:  
   `perfect.mp3`

¡Y listo! Al presionar el botón **"🎵 Perfect — Ed Sheeran"** arriba a la derecha (o al abrir la carta final), la canción comenzará a sonar de fondo.

Para enviarle un enlace por WhatsApp o con un código QR el día del aniversario:
1. **Netlify Drop (la forma más fácil sin programar):**
   - Entra en [app.netlify.com/drop](https://app.netlify.com/drop)
   - Arrastra la carpeta `aniversario-web` completa.
   - En 5 segundos tendrás un enlace público como `nuestra-historia.netlify.app`.
2. **Vercel o GitHub Pages:** También es 100% compatible.
