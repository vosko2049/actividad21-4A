# Ejercicio 1B: Despliegue de blog Jekyll en Amazon S3

## 1. Preparación del sitio Jekyll
- Se ajustó `_config.yml` con `baseurl: ""` y `url: "http://iaw-actividad21-1B-apellido-nombre.s3-website-REGION.amazonaws.com"`.
- Se compiló el sitio con `bundle exec jekyll build`.
- Se verificó la existencia de `_site/index.html` y `_site/404.html`.

## 2. Creación y configuración del bucket S3
- Bucket creado: `iaw-actividad21-1B-apellido-nombre` en la región `REGION`.
- Se desactivó **Bloquear todo el acceso público** y se confirmó el aviso.
- Se habilitó **Alojamiento de sitios web estáticos** con `index.html` como documento de índice y `404.html` como documento de error.
- Se aplicó la política de lectura pública (`s3:GetObject`) sobre `arn:aws:s3:::iaw-actividad21-1B-apellido-nombre/*`.

## 3. Subida y verificación en el endpoint web
- Se subió el contenido interior de `_site/` desde **Objetos → Cargar**.
- Se comprobó el acceso desde el endpoint web de S3 en:
  - Portada
  - Una entrada del blog
  - Una página interna
  - Una URL inexistente (mostrando `404.html`)