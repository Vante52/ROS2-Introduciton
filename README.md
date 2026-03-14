# Introducción a ROS 2

Repositorio de apoyo para una clase introductoria de **ROS 2** usando **turtlesim** y herramientas de introspección como `ros2` y `rqt`.

> Este repositorio está pensado como material de clase y guía práctica para entender el **ROS graph**, los **nodos**, los **tópicos**, los **servicios**, los **parámetros** y algunos comandos esenciales de ROS 2.

---

## Objetivos de aprendizaje

Al finalizar esta guía deberías poder:

- Entender qué es **ROS 2** y para qué se usa.
- Comprender qué es el **ROS graph**.
- Identificar y ejecutar **nodos**.
- Inspeccionar **tópicos**, **servicios**, **acciones** y **parámetros**.
- Crear un **workspace** básico.
- Entender la diferencia entre un paquete `ament_cmake` y `ament_python`.
- Realizar una práctica básica con **turtlesim**.

---

## Contenido

- [Prerrequisitos](#prerrequisitos)
- [Configuración del entorno](#configuración-del-entorno)
- [Instalación de turtlesim y rqt](#instalación-de-turtlesim-y-rqt)
- [Comandos base de ROS 2](#comandos-base-de-ros-2)
- [Hands-on con turtlesim](#hands-on-con-turtlesim)
- [ROS Domain ID](#ros-domain-id)
- [Nodos](#nodos)
- [Tópicos](#tópicos)
- [Servicios](#servicios)
- [Parámetros](#parámetros)
- [Workspace y packages](#workspace-y-packages)
- [Wiki del repositorio](#wiki-del-repositorio)
- [Referencias oficiales](#referencias-oficiales)

---

## Prerrequisitos

Antes de empezar debes tener instalado ROS 2:

- **ROS 2 Jazzy** para **Ubuntu 24.04**
- **ROS 2 Humble** para **Ubuntu 22.04**

Consulta la documentación oficial:

- [Instalación de ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html)
- [Instalación de ROS 2 Humble](https://docs.ros.org/en/humble/Installation.html)

---

## Configuración del entorno

Para no tener que ejecutar `source` manualmente en cada terminal, puedes agregar el entorno de ROS 2 a tu `~/.bashrc`.

### Si usas Jazzy

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
