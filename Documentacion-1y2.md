# Documentación de prácticas: Git y GitHub

**Alumno**:Franco Molina Javier                     
**Profesor**:Diego Alberto Bollas Paredes               
**Materia:** Fundamentos de ING. de Software                       
**Semestre**:5 Semestre                                         
**Carrera**:ING. Sistemas Computacionales

# 1. Introducción

En estas dos prácticas se trabajó con Git y GitHub para aprender a administrar proyectos mediante el control de versiones. Se realizaron operaciones como crear repositorios, guardar cambios, consultar historiales, trabajar con ramas y colaborar mediante solicitudes de extracción (*Pull Requests*).

# 2. Práctica 1: Mi primer repositorio, de local a GitHub

## 2.1. Objetivo

Crear un repositorio local, guardar diferentes versiones de un proyecto mediante commits, revisar los cambios realizados y publicar el repositorio en GitHub.

## 2.2. Desarrollo de la práctica

### Paso 1. Crear la carpeta e iniciar el repositorio

Primero se abrió Git Bash y se creó una carpeta llamada `practica-git`. Después se ingresó a ella y se inicializó el repositorio.

**Comandos utilizados:**

```bash
mkdir practica-git
cd practica-git
git init
```

**Resultado obtenido:**

Se creó correctamente la carpeta y Git inicializó un repositorio vacío. La terminal mostró el mensaje `Initialized empty Git repository`, confirmando que el repositorio estaba listo para utilizarse.

### Paso 2. Consultar el estado del repositorio

Se utilizó el comando `git status` para comprobar el estado inicial.

```bash
git status
```

**Resultado obtenido:**

La terminal mostró que el repositorio se encontraba en la rama `master` y que todavía no existían commits. Esto indicó que aún no había archivos registrados en el historial.

### Paso 3. Crear el primer archivo

Se creó un archivo llamado `pendientes.md`, que contendría una lista de actividades.

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```

**Resultado obtenido:**

El archivo se creó correctamente. Al consultar nuevamente el estado, apareció dentro de la sección `Untracked files`, lo que significa que Git todavía no estaba siguiendo ese archivo.

### Paso 4. Agregar el archivo y realizar el primer commit

Para comenzar a rastrear el archivo se utilizó `git add`. Posteriormente, se guardó la primera versión mediante un commit.

```bash
git add pendientes.md
git status
git commit -m "Crea lista de pendientes"
```

**Resultado obtenido:**

El archivo pasó al área de preparación y se creó correctamente el primer commit con el mensaje `Crea lista de pendientes`.

Con esto se guardó la primera versión del proyecto.

### Paso 5. Realizar un segundo cambio

Se agregaron dos actividades nuevas al archivo `pendientes.md`.

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```

Para revisar las modificaciones se utilizó:

```bash
git diff
```

**Resultado obtenido:**

Git mostró las dos líneas nuevas agregadas al archivo, identificándolas con el símbolo `+`. Esto permitió comprobar los cambios antes de guardarlos.

Después se agregaron las modificaciones y se creó el segundo commit:

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```

El segundo commit se realizó correctamente.

### Paso 6. Crear un tercer commit

Se creó un archivo llamado `README.md` con una breve descripción del proyecto.

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```

**Resultado obtenido:**

Se creó correctamente el archivo `README.md` y se guardó mediante el tercer commit con el mensaje `Agrega README`.

### Paso 7. Consultar el historial de cambios

Para revisar las versiones guardadas se utilizó:

```bash
git log --oneline
```

**Resultado obtenido:**

La terminal mostró los tres commits realizados:

```text
77a6edd Agrega README
bc37bb1 Agrega dos tareas a la lista
3e75b2f Crea lista de pendientes
```

Los identificadores permiten distinguir cada versión del proyecto y los mensajes describen los cambios realizados.

### Paso 8. Crear un repositorio en GitHub

Después de completar el trabajo local, se ingresó a GitHub para crear un repositorio remoto llamado `Practica-git`.

Se realizaron las siguientes acciones:

1. Ingresar a GitHub.
2. Seleccionar la opción para crear un nuevo repositorio.
3. Establecer el nombre `Practica-git`.
4. Dejar el repositorio vacío, sin agregar archivos iniciales.
5. Confirmar la creación.

**Resultado obtenido:**

Se creó correctamente el repositorio remoto, que posteriormente se utilizaría para publicar el proyecto local.

### Paso 9. Conectar el repositorio local con GitHub

Para conectar ambos repositorios se utilizó el comando `git remote add origin`.

```bash
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
```

Para comprobar la conexión se ejecutó:

```bash
git remote -v
```

**Resultado obtenido:**

Git mostró las direcciones configuradas para las operaciones de descarga (*fetch*) y publicación (*push*), confirmando que el repositorio remoto estaba conectado correctamente.

### Paso 10. Publicar el proyecto

Finalmente, se estableció el nombre de la rama principal y se enviaron los archivos a GitHub.

```bash
git branch -M master
git push -u origin master
```

**Resultado obtenido:**

La terminal confirmó que los objetos fueron procesados y enviados correctamente al repositorio remoto.

Al consultar el repositorio desde el navegador se comprobó que aparecían los archivos `README.md` y `pendientes.md`, así como los tres commits realizados.

**Práctica 1 completada.**

---

# 3. Práctica 2: Trabajo con ramas y Pull Requests en GitHub

## 3.1. Objetivo

Aprender a trabajar con diferentes ramas dentro de un repositorio, realizar modificaciones independientes, publicar los cambios en GitHub y utilizar Pull Requests para fusionarlos con la rama principal.

## 3.2. Desarrollo de la práctica

### Paso 1. Simular una modificación incorrecta

Primero se agregó un texto equivocado al archivo `pendientes.md` para simular un cambio no deseado.

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
```

**Resultado obtenido:**

Git guardó la modificación mediante un nuevo commit con el identificador `929f90f`.

Posteriormente se consultó el historial:

```bash
git log --oneline
```

Esto permitió identificar el nuevo commit y revisar las versiones anteriores.

### Paso 2. Intentar revertir el último commit

Se intentó utilizar el comando `git revert HEAD` para revertir el último commit.

```bash
git revert HEAD
```

Durante este procedimiento se abrió el editor Vim para confirmar el mensaje del commit de reversión. Sin embargo, la terminal mostró un error relacionado con el editor.

Se revisó el estado de los archivos y se utilizó el siguiente comando para descartar una modificación pendiente:

```bash
git restore pendientes.md
git status
```

**Resultado obtenido:**

Git indicó que el directorio de trabajo estaba limpio (`working tree clean`).

Es importante mencionar que `git restore` permite descartar modificaciones locales no confirmadas, pero no elimina por sí mismo un commit que ya se encuentra en el historial.

### Paso 3. Crear una nueva rama

Para trabajar en una modificación independiente se creó una rama llamada `agrega-seccion-metas`.

```bash
git switch -c agrega-seccion-metas
```

Después se consultaron las ramas disponibles:

```bash
git branch
```

**Resultado obtenido:**

Se creó correctamente la rama `agrega-seccion-metas`. El símbolo `*` indicó que esta era la rama activa, mientras que `master` permaneció como la rama principal.

### Paso 4. Modificar el archivo README

Dentro de la nueva rama se modificó el archivo `README.md` para agregar una sección llamada `Metas`.

Se utilizaron los siguientes comandos:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```

Para revisar los cambios se ejecutó:

```bash
git status
git diff
```

**Resultado obtenido:**

Git mostró las modificaciones realizadas en el archivo `README.md`, identificando las líneas nuevas:

- Título de la sección Metas.
- Dominar los comandos básicos de Git.
- Colaborar en un proyecto de GitHub.

Esto confirmó que los cambios se realizaron dentro de la rama de trabajo.

### Paso 5. Guardar los cambios mediante un commit

Una vez revisadas las modificaciones, se agregaron al área de preparación y se guardaron.

```bash
git add README.md
git commit -m "Agrega sección de metas al README"
```

**Resultado obtenido:**

Se creó correctamente el commit con el identificador `fa71d76` y el mensaje `Agrega sección de metas al README`.

La nueva versión quedó guardada dentro de la rama `agrega-seccion-metas`.

### Paso 6. Publicar la nueva rama en GitHub

Para enviar la rama al repositorio remoto se utilizó:

```bash
git push -u origin agrega-seccion-metas
```

**Resultado obtenido:**

Git confirmó que la nueva rama se publicó correctamente en GitHub y quedó configurada para realizar futuras operaciones de seguimiento.

### Paso 7. Crear una Pull Request

Después de publicar la rama se ingresó a GitHub para crear una solicitud de extracción (*Pull Request*).

Se realizaron las siguientes acciones:

1. Seleccionar la opción para crear una Pull Request.
2. Establecer `master` como rama de destino.
3. Seleccionar `agrega-seccion-metas` como rama de comparación.
4. Escribir el título `Agrega sección de metas al README`.
5. Agregar una descripción explicando los cambios realizados.
6. Enviar la solicitud.

**Resultado obtenido:**

Se creó correctamente la Pull Request número 1. GitHub permitió revisar los cambios realizados en el archivo `README.md` antes de incorporarlos a la rama principal.

### Paso 8. Revisar y fusionar los cambios

Dentro de la Pull Request se consultó la sección `Files changed` para verificar las modificaciones.

Se comprobó que las líneas de la sección Metas aparecían correctamente.

Posteriormente, se seleccionó la opción para confirmar la fusión (*Merge pull request*).

**Resultado obtenido:**

GitHub confirmó la fusión de los cambios en la rama principal. La Pull Request quedó integrada y se generó un commit de fusión.

### Paso 9. Actualizar el repositorio local

Después de realizar la fusión en GitHub, se regresó a Git Bash y se cambió a la rama principal.

```bash
git switch master
git pull
```

**Resultado obtenido:**

Git descargó los cambios del repositorio remoto y actualizó la rama `master`.

Se comprobó que el archivo `README.md` ya contenía la sección Metas.

### Paso 10. Consultar el historial y eliminar la rama de trabajo

Se consultó nuevamente el historial para comprobar la integración de los cambios.

```bash
git log --oneline
```

En el historial se identificaron los siguientes commits relacionados con el trabajo:

```text
30de106 Merge pull request #1
fa71d76 Agrega sección de metas al README
```

Finalmente, se eliminó la rama local que ya había sido fusionada:

```bash
git branch -d agrega-seccion-metas
```

**Resultado obtenido:**

Git confirmó que la rama `agrega-seccion-metas` fue eliminada correctamente.

La rama principal `master` conservó los cambios realizados durante la práctica.

**Práctica 2 completada.**

---


# 4. Conclusiones

En estas dos prácticas se aprendió a utilizar Git y GitHub para administrar proyectos y controlar sus versiones.

Se comprendió cómo crear repositorios, guardar cambios mediante commits, consultar el historial y trabajar con ramas independientes.

También se aprendió a utilizar Pull Requests para revisar y fusionar modificaciones en GitHub.

En general, las prácticas permitieron conocer el flujo básico de trabajo con Git, desde la creación de un proyecto hasta la colaboración y publicación de cambios.

---

# 5. Anexo: Investigación de términos y herramientas

## 5.1. Git

Es un sistema de control de versiones distribuido que permite registrar los cambios realizados en los archivos de un proyecto y consultar sus diferentes versiones.

## 5.2. GitHub

Es una plataforma que permite alojar repositorios Git en internet, compartir proyectos y colaborar con otros desarrolladores.

## 5.3. Repositorio

Es un espacio donde se almacenan los archivos de un proyecto y su historial de modificaciones. Puede ser local o remoto.

## 5.4. Commit

Es un registro de los cambios realizados en un proyecto. Cada commit tiene un identificador único y un mensaje descriptivo.

## 5.5. Staging Area

Es el área de preparación donde se colocan los archivos modificados que se desean incluir en el siguiente commit.

## 5.6. Branch (Rama)

Es una línea de desarrollo independiente que permite realizar modificaciones sin afectar directamente a la rama principal.

## 5.7. Master

Es el nombre de una rama que puede utilizarse como rama principal de un repositorio. En estas prácticas se utilizó para almacenar la versión principal del proyecto.

## 5.8. Origin

Es el nombre convencional que identifica al repositorio remoto conectado con un repositorio local.

## 5.9. Git Bash

Es una terminal que permite ejecutar comandos de Git y comandos de tipo Unix en Windows.

## 5.10. README.md

Es un archivo de documentación que contiene información general sobre un proyecto, como su descripción, objetivos e instrucciones.

## 5.11. Git Diff

Es un comando que permite comparar los cambios realizados en los archivos con una versión anterior, mostrando las líneas agregadas y eliminadas.

## 5.12. Git Log

Es un comando que permite consultar el historial de commits realizados en un repositorio.

## 5.13. Git Restore

Es un comando que permite descartar modificaciones locales de archivos y recuperar su contenido desde una versión registrada.

## 5.14. Git Revert

Es un comando que crea un nuevo commit para revertir los cambios introducidos por otro commit, sin eliminar el historial anterior.

## 5.15. Git Switch

Es un comando que permite cambiar entre ramas de un repositorio. También puede utilizarse con `-c` para crear una rama nueva y cambiar a ella.

## 5.16. Git Remote

Es una función que permite administrar las conexiones con repositorios remotos. Se utiliza para vincular un repositorio local con GitHub.

## 5.17. Git Push

Es el comando que permite enviar commits y ramas desde un repositorio local hacia uno remoto.

## 5.18. Git Pull

Es un comando que obtiene los cambios del repositorio remoto y los integra en la rama local actual.

## 5.19. Pull Request

Es una solicitud que permite proponer cambios de una rama para que sean revisados e integrados en otra rama. En GitHub también permite discutir y revisar las modificaciones antes de fusionarlas.

## 5.20. Merge

Es el procedimiento mediante el cual se integran los cambios de una rama dentro de otra. Se utiliza para combinar diferentes líneas de desarrollo.

## 5.21. Merge Commit

Es un commit que registra la integración de dos ramas y permite conservar el historial de la fusión.

## 5.22. Vim

Es un editor de texto que funciona desde la terminal. Git puede abrirlo para solicitar mensajes de confirmación durante operaciones como `git commit` o `git revert`.

## 5.23. LF y CRLF

Son formatos utilizados para representar los saltos de línea en archivos de texto.

- **LF:** se utiliza comúnmente en Linux y macOS.
- **CRLF:** se utiliza comúnmente en Windows.

Durante las prácticas apareció una advertencia indicando que Git podía reemplazar los finales de línea LF por CRLF. Esta advertencia no impidió realizar los commits ni publicar los cambios.

## 5.24. Fetch

Es una operación que permite obtener información y cambios de un repositorio remoto sin integrarlos automáticamente en la rama local.

## 5.25. Git Branch

Es un comando que permite consultar, crear y eliminar ramas dentro de un repositorio.

## 5.26. Working Tree

Es el directorio de trabajo donde se encuentran los archivos del proyecto. Git compara su contenido con los cambios registrados para identificar modificaciones pendientes.
