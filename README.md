<div align="center">

# Sergio Romero

### Administrador de sistemas en formación · Kubernetes · Automatización

**`make todo` y dos entornos de producción-ready en un solo comando.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

</div>

---

## `$ whoami`

```console
sergio@asir:~$ whoami
Sergio Romero · estudiante de 2.º de Administración de Sistemas Informáticos en Red (ASIR)

sergio@asir:~$ ./estado.sh
[ OK ] Clúster Kubernetes local ............ k3d
[ OK ] Dos entornos (dev + prod) ........... desplegados con un solo comando
[ OK ] Manifiestos duplicados .............. ninguno (Kustomize: base + variantes)
[ OK ] 7 comprobaciones ejecutadas ......... con su salida real documentada
```

## `$ cat stack.txt`

Herramientas que he usado de verdad en mi proyecto final de curso:

| Área | Herramientas |
|---|---|
| Orquestación | Kubernetes (clúster local con **k3d**) · `kubectl` |
| Configuración | **Kustomize**: una base común y variantes con parches |
| Automatización | **Make**: Makefile con 8 objetivos |
| Servicios | Nginx · `hashicorp/http-echo` |
| Control de versiones | Git y GitHub: commits por fase y etiqueta de entrega |
| Entorno de trabajo | Ubuntu sobre WSL2 |

## `$ ls proyectos/`

### Biblioteca municipal de Villanorte en Kubernetes

Una aplicación de dos servicios (**web** y **catálogo**) desplegada en **desarrollo y producción sin duplicar un solo manifiesto**: una base común, una variante por entorno y un Makefile que lo gestiona todo.

| | Desarrollo | Producción |
|---|---|---|
| Namespace | `biblioteca-dev` | `biblioteca-prod` |
| Réplicas web / catálogo | 1 / 1 | 3 / 2 |
| Memoria de web | 128Mi | 256Mi |

- Base con 4 manifiestos, versiones de imagen fijas, requests y limits.
- Cambios por entorno con parches de Kustomize; la base no se toca.
- Makefile con `help`, `ver`, `validar`, `deploy`, `test`, `estado`, `borrar` y `todo`.
- `make validar` detecta errores **antes** de tocar el clúster; `make test` falla si un servicio no responde.

**[→ Ver el proyecto](https://github.com/Sergioromero5127/k8s-/tree/lab-biblioteca/labs/biblioteca)**

---

<div align="center">

*Hecho con Kustomize, un Makefile y bastantes `kubectl get pods`.*

</div>
