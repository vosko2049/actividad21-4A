---
title: Inicio
---

# Actividad 21: despliegue de sitios web estáticos

![Flujo de publicación con MkDocs](img/flujo.svg)

Este sitio, generado con **MkDocs** y el tema **Material for MkDocs**, documenta los ejercicios de la parte B de la Actividad 2.1. En ellos se publican sitios web estáticos generados con Jekyll y MkDocs en distintos servicios de hosting.

## Ejercicios documentados

| Ejercicio | Contenido |
| --- | --- |
| [Ejercicio 1B](ejercicio1B.md) | Blog Jekyll *Apuntes de IAW* en un bucket de Amazon S3 |
| [Ejercicio 2B](ejercicio2B.md) | Blog Lagrange con AWS Amplify conectado a GitHub (CI/CD) |
| [Ejercicio 3B](ejercicio3B.md) | Sitio del ejercicio 3A en AWS Amplify sin Git, subiendo un ZIP |
| [Ejercicio 4B](ejercicio4B.md) | Esta documentación en S3, servida por Amplify y por CloudFront |

## Comparativa de los despliegues

|  | 1B · S3 | 2B · Amplify + GitHub | 3B · Amplify sin Git | 4B · S3 + CloudFront |
| --- | --- | --- | --- | --- |
| ¿Quién compila? | Nosotros, en local | Amplify, en la nube | Nosotros, en local | Nosotros, en local |
| Cómo se sube | Contenido de `_site` al bucket | `git push` | ZIP con el contenido de `_site` | `aws s3 sync` de `site/` |
| HTTPS | No, solo HTTP | Sí | Sí | Sí, en CloudFront |
| Despliegue automático | No | Sí | No | No |

## Dónde está publicado este sitio

- **GitHub Pages**, con GitHub Actions: <https://vosko2049.github.io/actividad21-4A/>
- **Cloudflare Pages**: pendiente de conectar el repositorio y anotar aquí la URL `*.pages.dev` resultante.

## Tecnologías utilizadas

- **MkDocs** y **Material for MkDocs** para generar la documentación.
- **Python 3 y entorno virtual** en la instancia del laboratorio de AWS.
- **GitHub Actions** para compilar y publicar en GitHub Pages en cada `push` a `main`.
