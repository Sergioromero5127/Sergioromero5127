<div align="center">

<img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/banner.svg" alt="Sergio Romero García · Administrador de sistemas en formación" width="100%">

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectemos-0b3d1e?style=for-the-badge&logo=linkedin&logoColor=2ecc71&labelColor=000000)](https://www.linkedin.com/in/sergio-romero-garc%C3%ADa-980550393/)
[![Gmail](https://img.shields.io/badge/Gmail-Escr%C3%ADbeme-0b3d1e?style=for-the-badge&logo=gmail&logoColor=2ecc71&labelColor=000000)](mailto:sergioromero5127@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Sergioromero5127-0b3d1e?style=for-the-badge&logo=github&logoColor=2ecc71&labelColor=000000)](https://github.com/Sergioromero5127)

![Kubernetes](https://img.shields.io/badge/Kubernetes-0b3d1e?style=flat-square&logo=kubernetes&logoColor=2ecc71&labelColor=000000)
![Kustomize](https://img.shields.io/badge/Kustomize-0b3d1e?style=flat-square&logoColor=2ecc71&labelColor=000000)
![Make](https://img.shields.io/badge/Make-0b3d1e?style=flat-square&logo=gnu&logoColor=2ecc71&labelColor=000000)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-0b3d1e?style=flat-square&logo=ubuntu&logoColor=2ecc71&labelColor=000000)
![Git](https://img.shields.io/badge/Git-0b3d1e?style=flat-square&logo=git&logoColor=2ecc71&labelColor=000000)
![Nginx](https://img.shields.io/badge/Nginx-0b3d1e?style=flat-square&logo=nginx&logoColor=2ecc71&labelColor=000000)

<br>

**`make todo` y dos entornos desplegados con un solo comando.**

<img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/divider.svg" alt="" width="100%">

</div>

## `$ whoami`

```console
sergio@asir:~$ whoami
Sergio Romero García · estudiante de 2.º de Administración de Sistemas Informáticos en Red (ASIR)

sergio@asir:~$ ./estado.sh
[ OK ] Clúster Kubernetes local ............ k3d
[ OK ] Dos entornos (dev + prod) ........... desplegados con un solo comando
[ OK ] Manifiestos duplicados .............. ninguno (Kustomize: base + variantes)
[ OK ] 7 comprobaciones ejecutadas ......... con su salida real documentada
```

<div align="center"><img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/divider.svg" alt="" width="100%"></div>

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

<div align="center"><img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/divider.svg" alt="" width="100%"></div>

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
- `make validar` detecta errores **antes** de tocar el clúster; `make test` falla si un servicio no responde.

<details>
<summary><b>▶ Los 8 objetivos del Makefile</b></summary>

<br>

| Comando | Qué hace |
|---|---|
| `make help` | Muestra la ayuda (objetivo por defecto) |
| `make ver` | Muestra el YAML final de la variante, sin aplicarlo |
| `make validar` | Comprueba que todas las variantes se generan sin errores |
| `make deploy` | Aplica la variante y espera a que los Deployments estén listos |
| `make test` | Prueba web y catálogo desde un Pod temporal |
| `make estado` | Deployments y Services de todos los entornos |
| `make borrar` | Elimina la variante, con su namespace |
| `make todo` | Ejecuta `validar`, `deploy` y `test` en ese orden |

Se usa así: `make todo ENTORNO=produccion`

</details>

**[→ Ver el proyecto en GitHub](https://github.com/Sergioromero5127/k8s-/tree/lab-biblioteca/labs/biblioteca)**

<div align="center"><img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/divider.svg" alt="" width="100%"></div>

## `$ ./contacto.sh`

- **LinkedIn:** [Sergio Romero García](https://www.linkedin.com/in/sergio-romero-garc%C3%ADa-980550393/)
- **Correo:** [sergioromero5127@gmail.com](mailto:sergioromero5127@gmail.com)

<div align="center">

<img src="https://raw.githubusercontent.com/Sergioromero5127/Sergioromero5127/main/divider.svg" alt="" width="100%">

*Hecho con Kustomize, un Makefile y bastantes `kubectl get pods`.*

</div>
