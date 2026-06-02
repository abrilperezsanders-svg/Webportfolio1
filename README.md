# theapslab — portfolio

Sitio estático (HTML + CSS + fuentes + imágenes). Sin build, sin dependencias.

## Deploy automático con Vercel + GitHub

Una vez conectado, **cada `git push` redespliega solo**.

### 1 · Subir a GitHub
```bash
cd deploy
git init
git add .
git commit -m "theapslab portfolio"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/theapslab.git
git push -u origin main
```
(Crea antes el repositorio vacío en github.com → New repository, sin README.)

### 2 · Conectar en Vercel
1. vercel.com → **Add New… → Project → Import** el repo `theapslab`.
2. Framework Preset: **Other**. Build Command vacío. Output Directory vacío.
3. **Deploy**.

A partir de ahí, cada vez que hagas `git push` (o edites desde la web de GitHub), Vercel publica la versión nueva automáticamente. Las Preview Deployments aparecen en cada rama/PR.

### Actualizar el contenido
Cuando yo regenere la carpeta `deploy/`, reemplazas los archivos en tu copia local y:
```bash
git add .
git commit -m "actualización"
git push
```
