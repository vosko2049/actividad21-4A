# Ejercicio 4B — Despliegue de MkDocs (`actividad21-4A`) con S3, CloudFront y nota sobre Amplify

## Resumen
En este ejercicio se documenta la publicación del sitio de documentación **MkDocs** (`actividad21-4A`), generado en la instancia EC2 `IAW-4A` con entorno virtual Python (`~/actividad21-4A`) y código fuente gestionado en el repositorio `vosko2049/actividad21-4A` (`~/repo-4A`), utilizando **Amazon S3** y **Amazon CloudFront**, junto con la incidencia registrada respecto a **AWS Amplify**.

## 1. Compilación previa en `IAW-4A`
Con el entorno virtual activado dentro del repositorio clonado (`~/repo-4A`):

    source ~/actividad21-4A/bin/activate
    cd ~/repo-4A
    mkdocs build --clean

Comprobaciones realizadas:
- Verificación de `site/index.html` y de los activos estáticos generados.
- Revisión de enlaces internos y rutas en `mkdocs.yml` (`nav` con `index.md`, `ejercicio1B.md`, `ejercicio2B.md`, `ejercicio3B.md` y `ejercicio4B.md`).

## 2. Bucket público de Amazon S3 como origen
1. Creación de un bucket en Amazon S3 para los artefactos compilados de la documentación (por ejemplo, `actividad21-4a-docs-vosko2049`).
2. Configuración de **Permisos**:
   - Desactivación del bloqueo de acceso público según los requisitos del escenario de origen público.
   - Aplicación de política de lectura pública (`s3:GetObject`) limitada al ARN del bucket.
3. Carga del **contenido** de `site/` en la raíz del bucket (evitando anidar una carpeta `site/` adicional).
4. Activación de **Alojamiento de sitios web estáticos** en **Propiedades** con documento de índice `index.html` y documento de error `404.html`.

## 3. Distribución con Amazon CloudFront
1. Creación de una distribución en CloudFront apuntando al bucket S3 configurado.
2. Definición de `index.html` como **Default root object**.
3. Espera hasta que el estado cambie a **Deployed**.
4. Validación de carga desde la URL `https://<distribucion>.cloudfront.net` (portada, hojas de estilo, búsqueda y páginas `ejercicio1B`–`ejercicio4B`).

## 4. Nota sobre AWS Amplify
En este entorno/cuenta no es posible utilizar **AWS Amplify** para completar el flujo previsto (misma limitación ya encontrada en el Ejercicio 3B). Por ello:
- Se deja documentada la restricción del servicio en el bloque de Amplify.
- Se mantiene operativa y verificada la alternativa mediante **Amazon S3** (alojamiento estático / origen) y **Amazon CloudFront** (distribución HTTPS), complementada con el despliegue automatizado de la documentación en GitHub Pages (vía GitHub Actions) y Cloudflare Pages.

## 5. Publicación del documento en el repositorio

    cd ~/repo-4A
    git add docs/ejercicio4B.md mkdocs.yml
    git commit -m "Añadir documentación del ejercicio 4B"
    git push