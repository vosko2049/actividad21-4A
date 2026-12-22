# Ejercicio 3B: sitio del ejercicio 3A en AWS sin Git

Publicación del sitio del ejercicio 3A (Sendas Libres, tema Chirpy) en AWS
sin conectar ningún repositorio: se compila en local y se sube el resultado
a mano. AWS no compila nada; publica exactamente lo que se sube.

!!! warning "Incidencia en el laboratorio"
    El enunciado pide AWS Amplify sin Git, subiendo un ZIP de `_site` a un
    entorno `staging`. En la cuenta de alumno Amplify está bloqueado por
    permisos, así que el despliegue se ha realizado en un bucket S3 con
    alojamiento web estático, manteniendo el mismo procedimiento manual.

- **Repositorio:** `vosko2049/actividad21-3A`
- **Sitio en Netlify (3A):** <https://actividad21-3a-bosco.netlify.app/>
- **Bucket:** `iaw-actividad-3b-perez-bosco`
- **Endpoint web:** <http://iaw-actividad-3b-perez-bosco.s3-website-us-east-1.amazonaws.com>

## 1. Compilar el sitio

El sitio se sirve desde la raíz del bucket, así que se compila con una
configuración adicional, `_config.aws.yml`, que solo cambia la `url` por el
endpoint del bucket y deja `baseurl: ""`:

```bash
bundle install
bundle exec jekyll build --config _config.yml,_config.aws.yml
```

El resultado queda en `_site/`, con `index.html` en su raíz.

## 2. Crear el bucket y subir el sitio

1. Crear el bucket `iaw-actividad-3b-perez-bosco` en `us-east-1`.
2. Desactivar el bloqueo de acceso público.
3. Activar el alojamiento web estático con documento índice `index.html` y
   documento de error `404.html`.
4. Aplicar la política de lectura pública (`s3:GetObject` sobre
   `arn:aws:s3:::iaw-actividad-3b-perez-bosco/*`).
5. Subir **solo el contenido** de `_site`, desde la consola o con AWS CLI:

```bash
aws s3 sync _site/ s3://iaw-actividad-3b-perez-bosco --delete
```

## 3. Prueba de actualización

Se añadió al About la próxima salida del club. El cambio se subió a GitHub,
Netlify lo desplegó automáticamente, y para el bucket se repitió el proceso
manual: `git pull`, recompilar con `_config.aws.yml` y resubir el contenido
de `_site`. El cambio se comprobó en el endpoint del bucket.

## 4. Verificación

- [x] La portada carga con estilos desde el endpoint del bucket.
- [x] About, categorías, etiquetas, archivo y las tres rutas responden.
- [x] Una URL inexistente devuelve la página 404 del sitio.
- [x] No hay código fuente en el bucket (`_config.yml` devuelve 404).
- [x] La actualización manual se refleja en el bucket.
