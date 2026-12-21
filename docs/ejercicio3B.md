# Ejercicio 3B: Despliegue manual del sitio Jekyll en Amazon S3

En este ejercicio se publica el sitio web estático desarrollado en el Ejercicio 3A utilizando **Amazon S3** como servidor de alojamiento estático (alternativa a AWS Amplify sin Git cuando Amplify no está disponible).

> **Nota sobre la rama de trabajo:** Se utiliza una rama independiente llamada `bucket` para mantener la configuración específica de AWS (`baseurl: ""`) separada de la rama `gh-pages`.

---

## 1. Crear la rama `bucket` en local

Para no alterar la configuración de GitHub Pages, creamos y cambiamos a una nueva rama llamada `bucket`:

```bash
git checkout -b bucket
```

---

## 2. Preparar `_config.yml` y compilar el sitio

En Amazon S3 el sitio se sirve desde la raíz del dominio, por lo que debemos ajustar el archivo `_config.yml`:

1. Modifica la clave `baseurl` dejándola vacía:
   ```yaml
   baseurl: ""
   ```
2. Actualiza la clave `url` con el endpoint del sitio web estático que te proporcionará el bucket S3 (sustituyendo `NOMBRE-BUCKET` y `REGION` por los tuyos):
   ```yaml
   url: "http://iaw-actividad-3b-perez-bosco.s3-website-us-east-1.amazonaws.com"
   ```
3. Compila el sitio en local para generar la carpeta `_site`:
   ```bash
   bundle exec jekyll build
   ```
4. Comprueba que los archivos `_site/index.html` y `_site/404.html` se han generado correctamente.

---

## 3. Crear y configurar el bucket en Amazon S3 (Consola AWS)

1. Accede a la consola de **Amazon S3** y haz clic en **Crear bucket**.
2. Asigna un nombre único global, por ejemplo:
   `iaw-actividad21-3B-perez-bosco`
   y selecciona la región de trabajo.
3. En la pestaña **Permisos**, desactiva la opción **Bloquear todo el acceso público** y confirma el aviso de seguridad.
4. En la pestaña **Propiedades** → **Alojamiento de sitios web estáticos**, selecciona **Habilitar**:
   - **Documento de índice:** `index.html`
   - **Documento de error:** `404.html`
5. En la pestaña **Permisos** → **Política del bucket**, añade la siguiente política sustituyendo `NOMBRE BUCKET` por el nombre real de tu bucket:
   ```json
 {
  "Version": "2012-10-17",
  "Id": "Policy",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad-3b-perez-bosco/*"
    }
  ]
}
   ```

---

## 4. Subir el sitio compilado al bucket

### Opción A: Subida manual desde la consola web
1. Entra en tu bucket y ve a **Objetos** → **Cargar**.
2. Arrastra todo el **contenido** de la carpeta `_site` (es importante no subir la carpeta `_site` como tal, para que `index.html` quede en la raíz del bucket).
3. Haz clic en **Cargar** y espera a que finalice la transferencia
---

## 5. Comprobación y despliegue de la rama

1. En **Propiedades** → **Alojamiento de sitios web estáticos**, copia el **Punto de enlace del sitio web del bucket** (`http://iaw-actividad-3b-perez-bosco.s3-website-us-east-1.amazonaws.com`).
2. Ábrelo en el navegador y verifica que la portada, las imágenes, las páginas internas y un enlace inexistente (error 404) cargan correctamente.
3. Guarda y sube tus cambios en la rama `bucket`:
   ```bash
   git add .
   git commit -m "Ejercicio 3"
   git push -u origin bucket
   ```