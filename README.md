<div align="center">

<img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/banner.svg" alt="Sergio Romero García · Administrador de sistemas en formación" width="100%">

<br><br>

<a href="https://www.linkedin.com/in/sergio-romero-garc%C3%ADa-980550393/"><img src="https://img.shields.io/badge/LinkedIn-Conectemos-b45309?style=for-the-badge&logo=linkedin&logoColor=ff9a2e&labelColor=000000" alt="LinkedIn" height="52"></a>
&nbsp;&nbsp;
<a href="mailto:sergioromero5127@gmail.com"><img src="https://img.shields.io/badge/Gmail-Escr%C3%ADbeme-b45309?style=for-the-badge&logo=gmail&logoColor=ff9a2e&labelColor=000000" alt="Gmail" height="52"></a>
&nbsp;&nbsp;
<a href="https://github.com/Sergioromero5127"><img src="https://img.shields.io/badge/GitHub-Sergioromero5127-b45309?style=for-the-badge&logo=github&logoColor=ff9a2e&labelColor=000000" alt="GitHub" height="52"></a>

<br><br>

**`make todo` y dos entornos desplegados con un solo comando.**

</div>

---

## Sobre mí

Estudiante de 2.º de Administración de Sistemas Informáticos en Red (ASIR). Me gusta automatizar la infraestructura y que todo se pueda repetir con un comando.

## Stack

| | |
|---|---|
| **Orquestación** | Kubernetes (k3d) · kubectl |
| **Configuración** | Kustomize |
| **Automatización** | Make |
| **Servicios** | Nginx · http-echo |
| **Control de versiones** | Git · GitHub |
| **Entorno** | Ubuntu sobre WSL2 |

## Proyecto destacado

### Biblioteca municipal de Villanorte en Kubernetes

Dos servicios (web y catálogo) desplegados en **desarrollo y producción sin duplicar manifiestos**: una base común, una variante por entorno con Kustomize y un Makefile que lo gestiona todo.

| | Desarrollo | Producción |
|---|---|---|
| Namespace | `biblioteca-dev` | `biblioteca-prod` |
| Réplicas web / catálogo | 1 / 1 | 3 / 2 |
| Memoria de web | 128Mi | 256Mi |

`make validar` detecta errores antes de tocar el clúster y `make test` falla si un servicio no responde.

**[Ver el proyecto →](https://github.com/Sergioromero5127/k8s-/tree/lab-biblioteca/labs/biblioteca)**

---

## Contacto

[LinkedIn](https://www.linkedin.com/in/sergio-romero-garc%C3%ADa-980550393/) · [sergioromero5127@gmail.com](mailto:sergioromero5127@gmail.com)
