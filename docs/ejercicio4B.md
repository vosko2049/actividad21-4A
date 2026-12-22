# Ejercicio 4B: documentación MkDocs en S3, Amplify y CloudFront

La documentación del ejercicio 4A se sube a un bucket S3 público y se sirve de
dos formas desde el mismo bucket: con Amplify (parte A) y con una distribución
de CloudFront creada a mano (parte B).

!!! warning "Incidencia en el laboratorio"
    En la cuenta de alumno Amplify y CloudFront están bloqueados por
    permisos, así que la documentación se sirve directamente desde el
    endpoint web del bucket S3. Los pasos de Amplify y CloudFront quedan
    documentados abajo para ejecutarlos cuando estén disponibles.

- **Bucket:** `iaw-actividad-4b-perez-bosco`
- **Endpoint web:** <http://iaw-actividad-4b-perez-bosco.s3-website-us-east-1.amazonaws.com>

La política del bucket permite lectura pública (`s3:GetObject` para
cualquier principal sobre `arn:aws:s3:::iaw-actividad-4b-perez-bosco/*`),
que es lo que hace que el sitio sea visible sin credenciales. Sin
CloudFront no hay HTTPS ni caché de CDN: cada visita va directa a S3 y una
actualización se ve en cuanto se resuben los archivos, como se comprobó al
sustituir la primera versión subida por la documentación actualizada.

## 1. Compilar la documentación

En la instancia del laboratorio, con el entorno virtual activado:

```bash
source ~/actividad21-4A/bin/activate
cd ~/repo-4A
mkdocs build --clean
ls site/index.html site/404.html
```

El resultado queda en `site/`. El `site_url` de `mkdocs.yml` apunta a GitHub
Pages; si la URL principal pasara a ser la de CloudFront, habría que ajustarlo
y recompilar.

## 2. Bucket público

1. Crear el bucket `iaw-actividad-4b-perez-bosco` en la región de trabajo.
2. Desactivar el bloqueo de acceso público.
3. Activar el alojamiento web estático con `index.html` y `404.html`.
4. Aplicar la política de lectura pública sobre
   `arn:aws:s3:::iaw-actividad-4b-perez-bosco/*`.
5. Subir la documentación y comprobar el endpoint web:

```bash
aws s3 sync site/ s3://iaw-actividad-4b-perez-bosco --delete
```

Endpoint: `http://iaw-actividad-4b-perez-bosco.s3-website-us-east-1.amazonaws.com`
(ajustar la región si el bucket se crea en otra).

## 3. Parte A: el bucket alimenta a Amplify

1. **Amplify → Crear aplicación → Amazon S3**.
2. Elegir el bucket `iaw-actividad-4b-perez-bosco` sin prefijo (los archivos
   están en la raíz) y poner nombre de rama `main`.
3. Guardar e implementar y abrir `https://main.XXXX.amplifyapp.com`.
4. Volver a la política del bucket: Amplify añade una regla propia para poder
   leer el bucket. Copiar aquí la política completa resultante y explicar qué
   hace cada regla: la de lectura pública (`s3:GetObject` para `*`) y la que
   añade Amplify para su distribución.

## 4. Parte B: CloudFront delante del bucket

1. **CloudFront → Crear distribución**.
2. Origen: pegar a mano el endpoint web del bucket
   (`iaw-actividad-4b-perez-bosco.s3-website-us-east-1.amazonaws.com`), no el
   bucket que sugiere el desplegable, porque solo el endpoint web resuelve
   `index.html` y `404.html` como sitio estático.
3. Protocolo del origen: **solo HTTP**, porque el endpoint web de S3 no admite HTTPS.
4. Política de protocolo del visor: **redirigir HTTP a HTTPS**.
5. Resto de opciones por defecto, sin WAF. Objeto raíz por defecto: `index.html`.
6. Esperar a que el estado sea **Implementada** y abrir
   `https://dXXXXXXXX.cloudfront.net`.

## 5. Actualizar en los dos sitios

1. Editar una página de `docs/`, recompilar con `mkdocs build --clean` y
   sincronizar con `aws s3 sync site/ s3://iaw-actividad-4b-perez-bosco --delete`.
2. Comprobar qué se ve en cada URL: el endpoint de S3 y Amplify reflejan el
   cambio al momento; CloudFront puede tardar por la caché, y si hace falta se
   crea una invalidación (`/*`) en la distribución.
3. Anotar aquí las URL reales de Amplify y CloudFront y el resultado de la
   comprobación.
