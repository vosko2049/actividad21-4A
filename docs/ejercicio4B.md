# Ejercicio 4B: documentación MkDocs en S3, Amplify y CloudFront

La documentación del ejercicio 4A se sube a un bucket S3 público y se sirve de
dos formas desde el mismo bucket: con Amplify (parte A) y con una distribución
de CloudFront creada a mano (parte B).

!!! warning "Incidencia en el laboratorio"
    En la cuenta de AWS de la práctica Amplify y CloudFront presentaron
    restricciones de permisos. Los pasos quedan documentados para ejecutarlos
    en cuanto estén disponibles; hay que anotar aquí las URL reales y la
    política final del bucket, sin dar por hecho ningún despliegue.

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

1. Crear el bucket `iaw-actividad21-4B-perez-bosco` en la región de trabajo.
2. Desactivar el bloqueo de acceso público.
3. Activar el alojamiento web estático con `index.html` y `404.html`.
4. Aplicar la política de lectura pública sobre
   `arn:aws:s3:::iaw-actividad21-4B-perez-bosco/*`.
5. Subir la documentación y comprobar el endpoint web:

```bash
aws s3 sync site/ s3://iaw-actividad21-4B-perez-bosco --delete
```

Endpoint: `http://iaw-actividad21-4B-perez-bosco.s3-website-us-east-1.amazonaws.com`
(ajustar la región si el bucket se crea en otra).

## 3. Parte A: el bucket alimenta a Amplify

1. **Amplify → Crear aplicación → Amazon S3**.
2. Elegir el bucket `iaw-actividad21-4B-perez-bosco` sin prefijo (los archivos
   están en la raíz) y poner nombre de rama `main`.
3. Guardar e implementar y abrir `https://main.XXXX.amplifyapp.com`.
4. Volver a la política del bucket: Amplify añade una regla propia para poder
   leer el bucket. Copiar aquí la política completa resultante y explicar qué
   hace cada regla: la de lectura pública (`s3:GetObject` para `*`) y la que
   añade Amplify para su distribución.

## 4. Parte B: CloudFront delante del bucket

1. **CloudFront → Crear distribución**.
2. Origen: pegar a mano el endpoint web del bucket
   (`iaw-actividad21-4B-perez-bosco.s3-website-us-east-1.amazonaws.com`), no el
   bucket que sugiere el desplegable, porque solo el endpoint web resuelve
   `index.html` y `404.html` como sitio estático.
3. Protocolo del origen: **solo HTTP**, porque el endpoint web de S3 no admite HTTPS.
4. Política de protocolo del visor: **redirigir HTTP a HTTPS**.
5. Resto de opciones por defecto, sin WAF. Objeto raíz por defecto: `index.html`.
6. Esperar a que el estado sea **Implementada** y abrir
   `https://dXXXXXXXX.cloudfront.net`.

## 5. Actualizar en los dos sitios

1. Editar una página de `docs/`, recompilar con `mkdocs build --clean` y
   sincronizar con `aws s3 sync site/ s3://iaw-actividad21-4B-perez-bosco --delete`.
2. Comprobar qué se ve en cada URL: el endpoint de S3 y Amplify reflejan el
   cambio al momento; CloudFront puede tardar por la caché, y si hace falta se
   crea una invalidación (`/*`) en la distribución.
3. Anotar aquí las URL reales de Amplify y CloudFront y el resultado de la
   comprobación.
