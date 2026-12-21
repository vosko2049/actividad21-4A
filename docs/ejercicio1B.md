# Ejercicio 1B: blog Jekyll en un bucket de Amazon S3

Publicación del blog del ejercicio 1A (*Apuntes de IAW*) usando solo Amazon S3 como
servidor web: sin CDN, sin HTTPS y sin compilación en la nube.

## Datos del despliegue

- **Repositorio:** `vosko2049/actividad21-1A`
- **Bucket:** `iaw-actividad21-1b-perez-bosco`
- **Región:** `us-east-1`
- **Endpoint web:** <http://iaw-actividad21-1b-perez-bosco.s3-website-us-east-1.amazonaws.com>

## 1. Preparar el sitio

En GitHub Pages el sitio vive en una subcarpeta, así que `baseurl` es
`/actividad21-1A`. En S3 el sitio está en la raíz del bucket, por lo que hay que
compilar con otra configuración. Para no perder la de GitHub Pages se usa un
archivo aparte, `_config.s3.yml`:

```yaml
baseurl: ""
url: "http://iaw-actividad21-1b-perez-bosco.s3-website-us-east-1.amazonaws.com"
```

Compilación y comprobación de que se ha generado el sitio:

```bash
bundle exec jekyll build --config _config.yml,_config.s3.yml
ls _site/index.html _site/404.html
```

!!! warning "Error detectado en la primera subida"
    En el bucket se subió el código fuente (`index.md` sin compilar) en lugar del
    contenido de `_site/`, por lo que el endpoint mostraba el Markdown en bruto.
    Hay que volver a subir el contenido compilado y borrar los archivos fuente
    que queden en el bucket.

## 2. Crear y configurar el bucket

1. Crear el bucket `iaw-actividad21-1b-perez-bosco` en `us-east-1`.
2. En **Permisos**, desactivar **Bloquear todo el acceso público** y confirmar el aviso.
3. En **Propiedades → Alojamiento de sitios web estáticos**, activarlo con
   documento de índice `index.html` y documento de error `404.html`.
4. En **Permisos → Política del bucket**, aplicar la política de lectura pública:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaPublica",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-1b-perez-bosco/*"
    }
  ]
}
```

## 3. Subida y verificación

Primera subida desde la consola: en **Objetos → Cargar** se arrastra el
**contenido** de `_site/` (no la carpeta), de modo que `index.html` quede en la
raíz del bucket.

Comprobaciones en el endpoint web:

- [ ] Portada con los estilos del tema Minima.
- [ ] Una entrada del blog.
- [ ] Una página interna (`/about/`, `/contacto/`).
- [ ] Una URL inexistente muestra el `404.html` propio.

Segunda subida con AWS CLI (opcional), tras un cambio visible y recompilar:

```bash
aws s3 sync _site/ s3://iaw-actividad21-1b-perez-bosco --delete
```
