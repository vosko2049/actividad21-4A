# Ejercicio 3B: sitio del ejercicio 3A en AWS Amplify sin Git

Publicación del sitio del ejercicio 3A en Amplify sin conectar ningún
repositorio: primero arrastrando un ZIP en la consola y después con AWS CLI.
Amplify no compila nada; publica exactamente lo que se sube.

!!! warning "Incidencia en el laboratorio"
    En la cuenta de AWS de la práctica no fue posible utilizar Amplify por
    restricciones de permisos, así que este despliegue queda pendiente de
    realizar cuando el servicio esté disponible. La memoria anterior
    documentaba una alternativa con S3 que no corresponde a este ejercicio.

## 1. Preparar el ZIP

El sitio 3A se sirve desde la raíz del dominio, así que se compila con
`baseurl: ""` y la `url` de Amplify cuando se conozca:

```bash
bundle exec jekyll build
cd _site && zip -r ../sitio.zip . && cd ..
```

Es importante comprimir el **contenido** de `_site`, de modo que `index.html`
quede en la raíz del ZIP y no dentro de una carpeta `_site/`.

## 2. Despliegue manual (arrastrar)

1. **Amplify → Crear aplicación → Implementar sin Git**.
2. Nombre de la rama (entorno): `staging`.
3. Arrastrar `sitio.zip`, guardar e implementar.
4. Abrir `https://staging.XXXX.amplifyapp.com` y comprobar portada, páginas
   internas, imágenes y una URL inexistente.
5. Hacer un cambio, regenerar el ZIP y subirlo con **Implementar
   actualizaciones** en la misma rama `staging`.

## 3. Segunda rama con AWS CLI (opcional)

```bash
aws amplify create-branch --app-id <APP_ID> --branch-name main
aws amplify create-deployment --app-id <APP_ID> --branch-name main
# subir el ZIP a la URL firmada que devuelve el comando anterior
aws amplify start-deployment --app-id <APP_ID> --branch-name main --job-id <JOB_ID>
```

Así quedan dos entornos sin usar Git: `staging` para pruebas y `main` como
versión definitiva.

## 4. Verificación

- [ ] `staging` responde con HTTPS y los estilos cargan.
- [ ] La actualización con un nuevo ZIP se refleja sin tocar Git.
- [ ] (Opcional) La rama `main` creada por CLI sirve la versión definitiva.
