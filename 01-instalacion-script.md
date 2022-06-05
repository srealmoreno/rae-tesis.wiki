# 🔧 Instalación de Herramientas

Instalación de herramientas necesarias para la elaboración de las prácticas
utilizando un script de bash.

## 📋 Requisitos

- Sistema operativo Linux 🐧
  - [Ubuntu ⭕️](#ubuntu-️)
    - Bionic (18.04)
    - Focal (20.04)
    - Derivados
  - [Debian ꩜](#debian-)
    - Buster (10)
    - Bullseye (11)
  - [Kali 🐉](#kali-)
    - Rolling (2022
- Usuario con permisos sudo 🥷
  
## 🔗 Alternativas

Si tu sistema operativo no aparece en la lista o si el script falla, puedes instalar
las herramientas de forma manual. visita [Alternativas de instalación](02-instalacion-alternativas)

## 📦 Instalación

### Ubuntu ⭕️

[![Ubuntu script install - tests](https://github.com/srealmoreno/rae-tesis/actions/workflows/01-tests-rae-ubuntu-install.yml/badge.svg)](https://github.com/srealmoreno/rae-tesis/actions/workflows/01-tests-rae-ubuntu-install.yml)

1. Descarga el script de instalación

    ```bash
    wget https://raw.githubusercontent.com/srealmoreno/rae-tesis/main/scripts/rae-ubuntu-install.sh
    ```

2. Dar permisos de ejecución

    ```bash
    chmod +x rae-ubuntu-install.sh
    ```

3. Ejecuta el script

    ```bash
    sudo ./rae-ubuntu-install.sh
    ```

    ¿Cómo se utiliza el script? ver más [abajo](#-ejecución)

### Debian ꩜

[![Debian script install - tests](https://github.com/srealmoreno/rae-tesis/actions/workflows/02-tests-rae-debian-install.yml/badge.svg)](https://github.com/srealmoreno/rae-tesis/actions/workflows/02-tests-rae-debian-install.yml)

1. Descarga el script de instalación

    ```bash
    wget https://raw.githubusercontent.com/srealmoreno/rae-tesis/main/scripts/rae-debian-install.sh
    ```

2. Dar permisos de ejecución

    ```bash
    chmod +x rae-debian-install.sh
    ```

3. Ejecuta el script

    ```bash
    sudo ./rae-debian-install.sh
    ```

    ¿Cómo se utiliza el script? ver más [abajo](#-ejecución)

### Kali 🐉

[![🐉 Kali script install - tests](https://github.com/srealmoreno/rae-tesis/actions/workflows/03-tests-rae-kail-install.yml/badge.svg)](https://github.com/srealmoreno/rae-tesis/actions/workflows/03-tests-rae-kail-install.yml)

1. Descarga el script de instalación

    ```bash
    wget https://raw.githubusercontent.com/srealmoreno/rae-tesis/main/scripts/rae-kali-install.sh
    ```

2. Dar permisos de ejecución

    ```bash
    chmod +x rae-kali-install.sh
    ```

3. Ejecuta el script

    ```bash
    sudo ./rae-kali-install.sh
    ```

    ¿Cómo se utiliza el script? ver más [abajo](#-ejecución)

## 🚀 Ejecución

El script recibe por parámetro al menos una opción:

<!-- markdownlint-disable MD013 -->
```markdown
usage: sudo $0 [-h] [-a] [-d] [-g] [-v] [-i] [-t]
  tools installer for RAE labs - UNAN León

  optional arguments:
    -h, --help                   show this help message and exit
    -a, --all                    install all tools, import docker images and gns3 templates
    -d, --install-docker         install docker
    -g, --install-gns3           install gns3
    -v, --install-virtualbox     install virtualbox
    -i, --import-docker-image    import docker image (srealmoreno/rae-tesis:latest)
    -t, --import-gns3-templates  import templates for gns3 (pc, router, switch)
```
<!-- markdownlint-restore -->

- **-h**, **--help**: Muestra este mensaje de ayuda
- **-a**, **--all**: Instala todas las herramientas, importa las imágenes de docker
  y las plantillas de gns3.
- **-d**, **--install-docker**: Instala docker.
- **-g**, **--install-gns3**: Instala gns3.
- **-v**, **--install-virtualbox**: Instala virtualbox.
- **-i**, **--import-docker-image**: Importa la imagen de docker (srealmoreno/rae-tesis:latest).
- **-t**, **--import-gns3-templates**: Importa las plantillas de gns3 (pc, router,
  switch).

Si todo está correcto, deberías de tener una salida similar a la siguiente:
> ![Ejecución del script de manera exitosa](./assets/script-installation-success.png)

**Atención ⚠️**: Para poder utilizar las herramientas, es necesario que cierres sesión.
