# actividad21-4A · Documentación de la Actividad 2.1

Sitio **MkDocs** con el tema Material que documenta los ejercicios 1B, 2B,
3B y 4B de la Actividad 2.1.

- **GitHub Pages (4A):** https://vosko2049.github.io/actividad21-4A/
  Compilado y publicado con GitHub Actions en cada push a `main`.
- **Cloudflare Pages (4A):** pendiente de conectar el repositorio.
- **S3 (4B):** el contenido de `site/` compilado se sube a un bucket con
  alojamiento web estático. Amplify y CloudFront están bloqueados por los
  permisos de alumno, como se explica en la memoria del ejercicio 4B.

Compilar en local:

```bash
pip install mkdocs-material
mkdocs build --clean
```
