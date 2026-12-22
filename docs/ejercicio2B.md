# Ejercicio 2B: blog Lagrange con AWS Amplify y GitHub (CI/CD)

Conexión del repositorio del ejercicio 2A a AWS Amplify para que cada `git push`
compile el sitio en la nube y lo publique con HTTPS.

!!! warning "Incidencia en el laboratorio"
    En la cuenta de AWS de la práctica no fue posible crear ni gestionar
    aplicaciones en Amplify por restricciones de permisos. Como alternativa
    temporal el sitio compilado se publicó en el bucket
    `iaw-actividad-2b-perez-bosco` (endpoint:
    <http://iaw-actividad-2b-perez-bosco.s3-website-us-east-1.amazonaws.com>).
    El repositorio ya queda preparado para Amplify; cuando el servicio esté
    disponible solo falta crear la app siguiendo los pasos de abajo y anotar
    aquí la URL resultante.

## 1. Preparar el repositorio

El `_config.yml` principal se mantiene para GitHub Pages
(`baseurl: "/actividad21-2A"`, salida en `docs/`). Para Amplify se añade
`_config.aws.yml`, que solo cambia lo necesario:

```yaml
baseurl: ""
url: "http://iaw-actividad-2b-perez-bosco.s3-website-us-east-1.amazonaws.com"
destination: _site
exclude:
  - vendor
  - docs
```

`destination: _site` es necesario porque el `amplify.yml` publica `_site`,
mientras que en local el sitio se genera en `docs/` para GitHub Pages.

En la raíz del repositorio se crea `amplify.yml`:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - ruby -v
        - gem install bundler
        - bundle config set path 'vendor/bundle'
        - bundle install
    build:
      commands:
        - JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
  cache:
    paths:
      - 'vendor/**/*'
```

## 2. Crear la app en Amplify

1. **Amplify → Crear aplicación → GitHub**, autorizar y elegir el repositorio
   `actividad21-2A` y la rama `main`.
2. Comprobar que Amplify lee `amplify.yml` y que el directorio de salida es `_site`.
3. Guardar e implementar, siguiendo las fases Provision → Build → Deploy.
4. Abrir la URL `https://main.XXXX.amplifyapp.com`, escribirla en el `url` de
   `_config.aws.yml`, hacer `push` y comprobar que se redespliega solo.

## 3. Verificación

- [x] La portada carga con estilos desde el endpoint del bucket S3.
- [x] Los enlaces internos no llevan el prefijo `/actividad21-2A`.
- [ ] Un `push` a `main` dispara un nuevo despliegue sin intervención manual (pendiente de Amplify).
