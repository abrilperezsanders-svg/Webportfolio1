# theapslab — deploy

Sitio estático (HTML + CSS + fuentes + imágenes). Sin build, sin dependencias.

```
deploy/
├── index.html            ← portada
├── proyecto.html         ← ficha de proyecto (usa ?id=suigeneris|muse|salud|introspeccion)
├── colors_and_type.css
├── assets/               ← imágenes + vídeo del hero
├── fonts/                ← Neue Haas Grotesk (.ttf)
└── vercel.json
```

## 1 · Deploy en Vercel

**Opción A — sin instalar nada (drag & drop):**
1. Entra en vercel.com → **Add New… → Project**.
2. Arrastra el contenido de esta carpeta `deploy/` (no la carpeta, su interior).
3. Framework Preset: **Other**. Build Command: vacío. Output Directory: vacío. Deploy.

**Opción B — con la CLI:**
```bash
npm i -g vercel
cd deploy
vercel            # preview
vercel --prod     # producción
```

Tu dominio quedará como `https://theapslab.vercel.app` (o el que conectes en Settings → Domains).

## 2 · Llevarlo a WordPress

El sitio es HTML puro, así que tienes dos caminos según lo que busques:

**A · Incrustar el sitio de Vercel (lo más rápido, recomendado)**
- Mantén el sitio en Vercel y muéstralo dentro de una página de WordPress con un iframe:
  ```html
  <iframe src="https://theapslab.vercel.app" style="width:100%;height:100vh;border:0"></iframe>
  ```
- O mejor: apunta un subdominio (p. ej. `portfolio.tudominio.com`) a Vercel desde Settings → Domains. WordPress queda en el dominio principal y el portfolio en el subdominio.

**B · Subir los archivos al hosting de WordPress (sin iframe)**
- Por FTP/Administrador de archivos, sube el contenido de `deploy/` a una subcarpeta dentro de `public_html`, por ejemplo `/portfolio/`.
- Quedará accesible en `https://tudominio.com/portfolio/`.
- WordPress no interfiere con archivos `.html` servidos desde una subcarpeta propia.

**C · Pegar el markup en una página (avanzado)**
- Si quieres que viva como una página de WordPress, necesitarás un tema/plantilla a medida y mover las rutas de `assets/`, `fonts/` y el CSS a la librería de medios o a la carpeta del tema. Es la opción con más trabajo; A o B son preferibles.

> Nota: el vídeo del hero (`assets/hero-transition.mp4`) se carga solo si el archivo existe; si no, queda la imagen de fondo. El formulario de contacto es `mailto:` directo, no necesita backend.
