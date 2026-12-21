# Ejercicio 2B — Despliegue de blog Jekyll en Amazon S3

## 1. Motivo de la adaptación a Amazon S3
El enunciado original planteaba el despliegue mediante AWS Amplify. Sin embargo, debido a restricciones de permisos en la cuenta de AWS utilizada para la práctica, no es posible crear ni gestionar aplicaciones en Amplify. Por este motivo, se ha adaptado el ejercicio para desplegar el sitio estático compilado en Amazon S3 con alojamiento de sitios web estáticos.

---

## 2. Datos del despliegue
- **Repositorio / Proyecto local:** `C:\GitHub\actividad21-2A`
- **Generador estático y tema:** Jekyll con el tema **Lagrange**
- **Carpeta de compilación:** `docs/`
- **Nombre del bucket S3:** `iaw-actividad-2b-perez-bosco`
- **Región:** `us-east-1`
- **Punto de enlace del sitio web estático:** `http://iaw-actividad-2b-perez-bosco.s3-website-us-east-1.amazonaws.com`

---

## 3. Preparación del entorno y compilación local
1. **Entorno en Windows:** Se instaló **RubyInstaller + DevKit (MSYS2)** para disponer de `ruby`, `gem` y `bundle` y poder compilar gemas nativas desde la terminal de VS Code.
2. **Instalación de dependencias:** Se ejecutó el siguiente comando en la raíz del proyecto para instalar las gemas necesarias del tema Lagrange (como `jekyll-sitemap ~> 1.3`):
   ```powershell
   bundle install
   ```
3. **Configuración de `_config.yml`:** Se ajustó la configuración para que los enlaces y recursos apunten correctamente al endpoint de S3 desde la raíz del bucket:
   ```yaml
   baseurl: ""
   url: "http://iaw-actividad-2b-perez-bosco.s3-website-us-east-1.amazonaws.com"
   ```
4. **Compilación del sitio:** Se generó el sitio web estático dentro de la carpeta `docs/`:
   ```powershell
   bundle exec jekyll build
   ```
   Tras compilar, dentro de `docs/` quedan generados los archivos finales (`index.html`, `404.html`, `about.html`, `assets/`, entradas del blog, `sitemap.xml`, etc.).

---

## 4. Configuración del bucket en Amazon S3
1. **Creación del bucket:** Se creó el bucket `iaw-actividad-2b-perez-bosco` en la región `us-east-1`.
2. **Acceso público:** En la pestaña **Permisos**, se desactivó la opción **Bloquear todo el acceso público** y se confirmó el cambio.
3. **Alojamiento de sitios web estáticos:** En la pestaña **Propiedades → Alojamiento de sitios web estáticos**, se habilitó el servicio configurando:
   - **Documento de índice:** `index.html`
   - **Documento de error:** `404.html`
4. **Política de bucket:** En **Permisos → Política del bucket**, se añadió una política de solo lectura pública para permitir el acceso HTTP a los objetos del sitio:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "LecturaPublica",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::iaw-actividad-2b-perez-bosco/*"
       }
     ]
   }
   ```

---

## 5. Subida del sitio y verificación
1. **Carga de archivos:** En **Objetos → Cargar**, se subió **únicamente el contenido interior** de la carpeta `docs/` (sin subir la propia carpeta `docs/` ni el código fuente del proyecto como `Gemfile` o `_config.yml`), de modo que `index.html` y `404.html` queden directamente en la raíz del bucket.
2. **Comprobación en el navegador:** Se accedió a `http://iaw-actividad-2b-perez-bosco.s3-website-us-east-1.amazonaws.com` verificando:
   - Carga correcta de la portada con los estilos del tema Lagrange.
   - Navegación funcional hacia páginas internas (`about.html`, `contact.html`, etc.) y entradas del blog.
   - Respuesta correcta de la página personalizada `404.html` al acceder a una ruta inexistente.

---