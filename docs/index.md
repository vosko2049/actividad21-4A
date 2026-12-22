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
| [Ejercicio 2B](ejercicio2B.md) | Blog Lagrange en S3 (alternativa a Amplify, bloqueado por permisos) |
| [Ejercicio 3B](ejercicio3B.md) | Sitio Chirpy del 3A subido a mano a S3 (alternativa a Amplify sin Git) |
| [Ejercicio 4B](ejercicio4B.md) | Esta documentación en S3 (Amplify y CloudFront bloqueados por permisos) |

## Comparativa de los despliegues

|  | 1B · S3 | 2B · S3 | 3B · S3 | 4B · S3 |
| --- | --- | --- | --- | --- |
| ¿Quién compila? | Nosotros, en local | Nosotros, en local | Nosotros, en local | Nosotros, en local |
| Cómo se sube | Contenido de `_site` al bucket | Contenido de `_site` al bucket | Contenido de `_site` al bucket | `aws s3 sync` de `site/` |
| HTTPS | No, solo HTTP | No, solo HTTP | No, solo HTTP | No, solo HTTP |
| Despliegue automático | No | No | No | No |

## Dónde está publicado este sitio

- **GitHub Pages**, con GitHub Actions: <https://vosko2049.github.io/actividad21-4A/>
- **Cloudflare Pages**: pendiente de conectar el repositorio y anotar aquí la URL `*.pages.dev` resultante.

## Tecnologías utilizadas

- **MkDocs** y **Material for MkDocs** para generar la documentación.
- **Python 3 y entorno virtual** en la instancia del laboratorio de AWS.
- **GitHub Actions** para compilar y publicar en GitHub Pages en cada `push` a `main`.
