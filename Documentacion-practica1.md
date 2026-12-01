# Práctica 1: Tu primer repositorio, de local a GitHub

**Alumno:** Javier  Franco Molina
**Materia:** Fundamentos de ING. de Software
**Práctica:** primer repositorio de local a git hub
**Escuela**: ITMA II
**Semestre**: 5 Semestre

---

# 1. Introducción

Git es un sistema de control de versiones que permite registrar los cambios realizados en los archivos de un proyecto a lo largo del tiempo. Gracias a esta herramienta es posible guardar diferentes versiones, consultar el historial de modificaciones y recuperar versiones anteriores cuando sea necesario.

Por otra parte, GitHub es una plataforma que permite alojar repositorios Git en internet, facilitando el almacenamiento, la administración y el acceso a los proyectos desde diferentes dispositivos.

En esta práctica se trabajó con Git Bash para crear un repositorio local, agregar archivos, realizar modificaciones y guardar tres versiones mediante commits. Posteriormente, se creó un repositorio en GitHub y se conectó con el repositorio local para publicar los archivos y su historial de cambios.

# 2. Objetivo

Crear un proyecto utilizando Git, aprender a administrar sus versiones mediante los comandos principales, revisar los cambios realizados y publicar el repositorio en GitHub.

# 3. Desarrollo de la práctica

## Paso 1. Crear la carpeta e iniciar el repositorio

Primero se abrió Git Bash y se creó una carpeta llamada `practica-git`. Después se ingresó a ella y se inicializó un repositorio utilizando el comando `git init`.

**Comandos utilizados:**

```bash
mkdir practica-git
cd practica-git
git init
```

**Descripción:**

- `mkdir`: permite crear una carpeta.
- `cd`: permite ingresar a una carpeta o cambiar de directorio.
- `git init`: inicializa un repositorio Git dentro de la carpeta actual.

**Resultado obtenido:**

Se creó correctamente la carpeta `practica-git` y Git inicializó un repositorio vacío. La terminal mostró un mensaje indicando que el repositorio había sido creado correctamente.

## Paso 2. Revisar el estado del repositorio

Después de inicializar el repositorio se utilizó el comando `git status` para comprobar su estado.

**Comando utilizado:**

```bash
git status
```

**Descripción:**

Este comando permite consultar el estado de los archivos, identificar cuáles todavía no están siendo rastreados por Git y conocer cuáles están preparados para guardarse en un commit.

**Resultado obtenido:**

La terminal mostró que el repositorio se encontraba en la rama `master` y que todavía no existían commits. Esto confirmó que el repositorio estaba vacío y listo para comenzar a trabajar.

## Paso 3. Crear el primer archivo

Se creó un archivo llamado `pendientes.md`, que contiene el título de una lista de actividades.

**Comando utilizado:**

```bash
echo "# Mi lista de pendientes" > pendientes.md
```

Posteriormente, se volvió a consultar el estado del repositorio:

```bash
git status
```

**Descripción:**

- `echo`: permite escribir texto desde la terminal.
- `>`: crea un archivo o reemplaza su contenido si ya existe.
- `pendientes.md`: es el nombre del archivo que se creó.

**Resultado obtenido:**

Se creó correctamente el archivo `pendientes.md`. Al ejecutar `git status`, apareció dentro de la sección `Untracked files`, indicando que Git todavía no estaba siguiendo ese archivo.

## Paso 4. Agregar el archivo y realizar el primer commit

Para que Git comenzara a rastrear el archivo, se agregó al área de preparación utilizando `git add`. Después se realizó el primer commit.

**Comandos utilizados:**

```bash
git add pendientes.md
git status
```

Posteriormente:

```bash
git commit -m "Crea lista de pendientes"
```

**Descripción:**

- `git add`: agrega archivos al área de preparación o *staging*.
- `git commit`: guarda una versión del proyecto en el historial.
- `-m`: permite escribir un mensaje que describe los cambios realizados.

**Resultado obtenido:**

El archivo `pendientes.md` quedó preparado para guardarse y se realizó correctamente el primer commit con el mensaje:

`Crea lista de pendientes`

Con esto se guardó la primera versión del proyecto.

## Paso 5. Realizar un segundo cambio

Después de crear el primer commit, se agregaron dos actividades nuevas al archivo `pendientes.md`.

**Comandos utilizados:**

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```

Se utilizó el comando `git diff` para revisar las modificaciones antes de guardarlas.

```bash
git diff
```

**Descripción:**

- `>>`: agrega contenido al final de un archivo sin eliminar el texto anterior.
- `git diff`: muestra las diferencias entre los archivos modificados y la última versión registrada.

**Resultado obtenido:**

Se agregaron correctamente las siguientes actividades:

- Aprender Git.
- Crear mi cuenta de GitHub.

Al ejecutar `git diff`, Git mostró las dos líneas nuevas identificadas con el símbolo `+`, indicando que eran modificaciones que todavía no se habían guardado en un commit.

Posteriormente, se agregaron los cambios al área de preparación y se creó el segundo commit.

```bash
git add pendientes.md
git commit -m "Agrega dos tareas a la lista"
```

El segundo commit se realizó correctamente, guardando las modificaciones del archivo.

## Paso 6. Crear un tercer commit con un archivo nuevo

Para continuar con la práctica se creó un segundo archivo llamado `README.md`, que contiene una breve descripción del proyecto.

**Comandos utilizados:**

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```

**Descripción:**

El archivo `README.md` se utiliza normalmente para presentar información general de un proyecto, como su nombre, descripción, instrucciones y características principales.

Con `git add README.md` se agregó el archivo al área de preparación y mediante `git commit` se guardó una nueva versión.

**Resultado obtenido:**

Se creó correctamente el archivo `README.md` y se realizó el tercer commit con el mensaje:

`Agrega README`

De esta manera, el repositorio ya contaba con tres versiones registradas.

## Paso 7. Revisar el historial de commits

Una vez realizados los tres commits, se consultó el historial de cambios del repositorio.

**Comando utilizado:**

```bash
git log --oneline
```

**Descripción:**

Este comando muestra el historial de commits en una sola línea por cada versión, incluyendo su identificador y el mensaje utilizado para describir los cambios.

**Resultado obtenido:**

Se mostraron los tres commits realizados durante la práctica:

```text
77a6edd Agrega README
bc37bb1 Agrega dos tareas a la lista
3e75b2f Crea lista de pendientes
```

Los resultados demuestran que Git registró correctamente las tres versiones del proyecto, desde la creación del archivo inicial hasta la incorporación del README.

## Paso 8. Crear el repositorio en GitHub

Después de completar el trabajo local, se ingresó a GitHub para crear un repositorio remoto.

Se realizaron los siguientes pasos:

1. Se ingresó a la página oficial de GitHub.
2. Se inició sesión en la cuenta.
3. Se seleccionó la opción para crear un nuevo repositorio.
4. Se estableció el nombre `Practica-git`.
5. Se dejó el repositorio vacío, sin agregar archivos iniciales.
6. Finalmente, se creó el repositorio.

**Resultado obtenido:**

Se creó correctamente el repositorio remoto llamado `Practica-git`, que serviría como destino para publicar el proyecto realizado localmente.

## Paso 9. Conectar el repositorio local con GitHub

Para establecer la conexión entre el repositorio local y el remoto se utilizó el comando `git remote add origin`, indicando la dirección del repositorio creado en GitHub.

**Comando utilizado:**

```bash
git remote add origin https://github.com/Javiery20/Practica-git.git
```

Después se comprobó la conexión:

```bash
git remote -v
```

**Descripción:**

- `git remote`: permite administrar las conexiones con repositorios remotos.
- `add`: agrega una nueva conexión.
- `origin`: es el nombre utilizado para identificar el repositorio remoto.
- `git remote -v`: muestra las direcciones configuradas para descargar y subir cambios.

**Resultado obtenido:**

La terminal mostró correctamente la dirección del repositorio de GitHub tanto para las operaciones de descarga (*fetch*) como para las de publicación (*push*).

## Paso 10. Publicar el proyecto en GitHub

Finalmente, se estableció el nombre de la rama principal como `master` y se enviaron los archivos y commits al repositorio remoto.

**Comandos utilizados:**

```bash
git branch -M master
git push -u origin master
```

**Descripción:**

- `git branch -M master`: cambia el nombre de la rama actual a `master`.
- `git push`: envía los commits del repositorio local al repositorio remoto.
- `-u`: establece la relación de seguimiento entre la rama local y la remota.
- `origin`: identifica el repositorio remoto.
- `master`: indica la rama que se va a publicar.

**Resultado obtenido:**

La terminal mostró que los objetos fueron procesados y enviados correctamente a GitHub. También confirmó la creación de la rama remota `master` y que quedó configurada para realizar futuros envíos.

Posteriormente, se ingresó al repositorio desde el navegador y se comprobó que aparecían los archivos `README.md` y `pendientes.md`, además de los tres commits realizados.

# 4. Resultados generales

Al finalizar la práctica se obtuvieron los siguientes resultados:

| Actividad | Resultado |
|---|---|
| Creación de la carpeta | Correcta |
| Inicialización del repositorio | Correcta |
| Creación de `pendientes.md` | Correcta |
| Primer commit | Correcto |
| Modificación de la lista | Correcta |
| Segundo commit | Correcto |
| Creación de `README.md` | Correcta |
| Tercer commit | Correcto |
| Consulta del historial | Correcta |
| Creación del repositorio en GitHub | Correcta |
| Conexión del repositorio remoto | Correcta |
| Publicación mediante `git push` | Correcta |

Se consiguió crear un repositorio local, registrar tres versiones diferentes del proyecto y publicarlo correctamente en GitHub.

# 5. Conclusiones

Durante esta práctica se aprendió a utilizar Git como herramienta de control de versiones y GitHub como plataforma para almacenar proyectos de manera remota.

Se comprendió la importancia de los commits, ya que permiten guardar diferentes versiones de un proyecto y consultar los cambios realizados en cada una. También se aprendió a utilizar comandos como `git status`, `git add`, `git commit`, `git diff` y `git log` para administrar los archivos y revisar su historial.

Finalmente, se logró conectar el repositorio local con GitHub mediante `git remote` y publicar el proyecto utilizando `git push`.

Esta práctica permitió comprender el funcionamiento básico de Git y GitHub, así como la utilidad que tienen para organizar proyectos, mantener un historial de modificaciones y compartir el trabajo realizado.

# 6. Anexo: Investigación de términos y herramientas desconocidas

## 6.1. Git

Git es un sistema de control de versiones distribuido que permite registrar los cambios realizados en los archivos de un proyecto. Su principal utilidad es mantener un historial de modificaciones y facilitar el trabajo sobre diferentes versiones.

## 6.2. GitHub

GitHub es una plataforma de alojamiento de repositorios Git que permite almacenar proyectos en internet, compartir código y colaborar con otras personas.

## 6.3. Repositorio

Es un espacio donde se almacena un proyecto junto con su historial de modificaciones. Puede ser local, cuando se encuentra en el equipo del usuario, o remoto, cuando está alojado en una plataforma como GitHub.

## 6.4. Commit

Es un registro de los cambios realizados en un proyecto. Cada commit cuenta con un identificador único y un mensaje que describe las modificaciones guardadas.

## 6.5. Staging Area

También conocida como área de preparación, es el espacio donde se colocan los archivos y modificaciones que se desean incluir en el siguiente commit.

## 6.6. Rama (Branch)

Es una línea de desarrollo dentro de un repositorio. Permite trabajar en diferentes versiones o características de un proyecto sin modificar directamente otra rama.

## 6.7. Master

Es el nombre de una rama que puede utilizarse como rama principal de un repositorio. En esta práctica se utilizó `master` para identificar la rama principal tanto local como remota.

## 6.8. Origin

Es el nombre convencional que se utiliza para identificar el repositorio remoto principal conectado a un repositorio local.

## 6.9. Git Bash

Es una aplicación que proporciona una terminal para ejecutar comandos de Git y comandos de tipo Unix en Windows. En esta práctica se utilizó para crear carpetas, administrar archivos y ejecutar las instrucciones de Git.

## 6.10. README.md

Es un archivo de documentación que generalmente contiene información sobre un proyecto, como su descripción, objetivos, instrucciones de instalación y uso.

## 6.11. Git Diff

Es una herramienta de Git que permite comparar los cambios realizados en los archivos con una versión anterior. Muestra las líneas agregadas y eliminadas.

## 6.12. Git Remote

Es una función que permite administrar las conexiones con repositorios remotos. Se utiliza para vincular un proyecto local con uno alojado en GitHub u otra plataforma.

## 6.13. Git Push

Es el comando que permite enviar los commits realizados en un repositorio local hacia un repositorio remoto.

## 6.14. Git Log

Es un comando que muestra el historial de commits realizados en un repositorio, permitiendo consultar sus identificadores, fechas y mensajes.

## 6.15. Untracked Files

Son archivos que se encuentran dentro de la carpeta del proyecto, pero que Git todavía no está siguiendo. Para comenzar a rastrearlos se utiliza el comando `git add`.

## 6.16. Git Init

Es el comando que inicializa un nuevo repositorio Git en una carpeta. A partir de ese momento se pueden comenzar a registrar los cambios realizados en el proyecto.

## 6.17. Git Status

Es un comando que muestra el estado actual del repositorio, indicando los archivos modificados, los archivos sin seguimiento y los cambios preparados para realizar un commit.

## 6.18. Git Add

Es el comando que permite agregar archivos o modificaciones al área de preparación antes de guardarlos mediante un commit.

## 6.19. Git Branch

Es un comando utilizado para consultar y administrar las ramas de un repositorio. En esta práctica se utilizó la opción `-M` para establecer el nombre de la rama principal.

## 6.20. Fetch y Push

Son operaciones relacionadas con los repositorios remotos:

- **Fetch:** obtiene información y cambios del repositorio remoto sin integrarlos automáticamente en la rama local.
- **Push:** envía los commits locales al repositorio remoto.

## 6.21. Advertencia LF y CRLF

Durante la práctica apareció una advertencia relacionada con los finales de línea de los archivos.

- **LF:** es un tipo de salto de línea utilizado comúnmente en Linux y macOS.
- **CRLF:** es un tipo de salto de línea utilizado comúnmente en Windows.

Git mostró una advertencia indicando que los finales de línea LF serían reemplazados por CRLF la próxima vez que modificara los archivos. Esta advertencia está relacionada con la compatibilidad entre sistemas operativos y no impidió realizar los commits ni publicar el proyecto.
