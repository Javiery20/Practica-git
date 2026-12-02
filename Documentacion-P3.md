# Práctica 3: Conflictos de fusión, stash y colaboración

* **Alumno:** Javier Franco Molina
* **Profesor:** Diego Alberto Bollas Paredes
* **Materia:** Fundamentos de ING. de Software
* **Carrera:** Ingeniería en Sistemas Computacionales
* **Semestre:** 5 Semestre

---

## Introducción

En este documento se presenta el desarrollo y la evidencia de la Práctica 3, organizada paso a paso conforme a las secciones, puntos de control y etapas finales solicitadas. Las capturas integradas respaldan el procedimiento realizado y los resultados obtenidos a lo largo de la actividad.

---

## Parte A. Guardar cambios a medias con `stash`

**Escenario:** estás editando algo y te piden corregir un error urgente en otra rama. No quieres hacer commit de algo incompleto.

### Paso 1. Partir de un estado limpio

```bash
cd practica-git
git switch master
git pull
git status
```
![Descripción](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1-p3.png?raw=true)

**Deberías ver:** `nothing to commit, working tree clean`.

### Paso 2. Empezar un cambio sin terminarlo

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

**Deberías ver:** `pendientes.md` como *modified*.
![2-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/2-p3.png?raw=true)

### Paso 3. Guardar el trabajo en el stash

```bash
git stash push -m "borrador de tareas"
git status
```

**Deberías ver:** el árbol de trabajo limpio otra vez. Tu cambio quedó guardado en un cajón temporal.

```bash
git stash list
```

**Deberías ver:** algo como `stash@{0}: On master: borrador de tareas`.
![3-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/3-p3.png?raw=true)

### Paso 4. Atender la urgencia

```bash
git switch -c corrige-readme
echo "Autor: TU NOMBRE" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```
![4-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/4-p3.png?raw=true)

### Paso 5. Recuperar tu borrador

```bash
git stash pop
git status
cat pendientes.md
```

**Deberías ver:** el cambio de `pendientes.md` de vuelta y `stash list` vacío.

![5-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/5-p3.png?raw=true)

Termina la tarea y guárdala:

```bash
git add .
git commit -m "Agrega tarea pendiente"
git push
```

![5.1-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/5.1-p3.png?raw=true)

### Punto de control A
- `git stash list` no muestra nada.
- `git log --oneline` incluye "Agrega autor al README" y "Agrega tarea pendiente".

![PA-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PA-p3.png?raw=true)

---

## Parte B. Provocar y resolver un conflicto de fusión

**Escenario:** dos ramas modifican **la misma línea** del mismo archivo. Git no sabe cuál conservar y te pide decidir.

### Paso 1. Crear dos ramas que parten del mismo punto

```bash
git switch master
git switch -c version-a
```
![1b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1b-p3.png?raw=true)
Edita la primera línea de `pendientes.md`:

```bash
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```
![1.1b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1.1b-p3.png?raw=true)

Ahora la otra rama, también desde `master`:

```bash
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```
![1.2b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1.2b-p3.png?raw=true)

> `sed` reemplaza la línea 1 del archivo. Si prefieres, puedes abrir `pendientes.md` en tu editor y cambiar el título a mano en cada rama.

### Paso 2. Fusionar la primera rama (sin problema)

```bash
git switch master
git merge version-a
```

**Deberías ver:** una fusión limpia (*Fast-forward*).

![2b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/2b-p3.png?raw=true)

### Paso 3. Fusionar la segunda rama (aquí aparece el conflicto)

```bash
git merge version-b
```

**Deberías ver:**

```
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```

![3b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/3b-p3.png?raw=true)

### Paso 4. Entender las marcas del conflicto

```bash
git status
cat pendientes.md
```

![4b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/4b-p3.png?raw=true)

La primera líneas del archivo se verán así:

```
<<<<<<< HEAD
# Lista de pendientes (versión A)
=======
# Pendientes del proyecto (versión B)
>>>>>>> version-b
```



| Marca | Significado |
|---|---|
| `<<<<<<< HEAD` | Inicio de **tu versión actual** (la de `master`). |
| `=======` | Separador entre ambas versiones. |
| `>>>>>>> version-b` | Fin de la versión que intentas fusionar. |

### Paso 5. Resolver el conflicto

1. Abre `pendientes.md` en tu editor.
2. Decide qué dejar: una de las versiones, o una combinación. Por ejemplo, dejar solo:
   ```
   # Lista de pendientes del proyecto
   ```
3. **Borra las tres marcas** (`<<<<<<<`, `=======`, `>>>>>>>`). Si se quedan en el archivo, el conflicto no está resuelto.

![5b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/5b-p3.png?raw=true)

### Paso 6. Finalizar la fusión

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
```

**Deberías ver:** un gráfico donde las ramas `version-a` y `version-b` se unen en un commit de fusión.

![6b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6b-p3.png?raw=true)

Limpia las ramas y sube el resultado:

```bash
git branch -d version-a version-b
git push
```

> **Si te asustas a mitad del conflicto:** `git merge --abort` cancela la fusión y regresa todo al estado anterior.

![6.1b-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6.1b-p3.png?raw=true)

### Punto de control B
- `git status` indica `nothing to commit, working tree clean`.
- `grep -r "<<<<<<<" .` no devuelve resultados (no quedaron marcas).
- El historial muestra el commit "Resuelve conflicto de título en pendientes".

![PB-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PB-p3.png?raw=true)

---

## Parte C. Simular colaboración: dos copias del mismo repositorio

**Escenario:** tú y una compañera trabajan en el mismo proyecto. Simularemos a la compañera clonando el repositorio en otra carpeta.

### Paso 1. Clonar una segunda copia

Sal de la carpeta actual y clona:

```bash
cd ..
git clone git@github.com:TU-USUARIO/practica-git.git practica-git-companera
cd practica-git-companera
```

![1C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1C-p3.png?raw=true)

### Paso 2. La "compañera" hace un cambio y lo sube

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

![2C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/2C-p3.png?raw=true)

### Paso 3. Tú todavía no tienes ese cambio

Regresa a tu carpeta original:

```bash
cd ../practica-git
git log --oneline -3
```

**Deberías ver:** que el commit de la compañera **no** aparece aún.

![3C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/3C-p3.png?raw=true)

### Paso 4. Ver qué hay en el remoto antes de traerlo

```bash
git fetch
git log --oneline master..origin/master
```

**Deberías ver:** el commit "Compañera: agrega tarea de documentación". `fetch` descarga la información pero **no modifica** tus archivos.

![4C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/4C-p3.png?raw=true)

### Paso 5. Traer los cambios

```bash
git pull
cat pendientes.md
```

**Deberías ver:** la tarea de tu compañera ya en tu archivo.

![5C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/5C-p3.png?raw=true)

### Paso 6. Un `push` rechazado (muy común)

Ahora tú haces un cambio **sin hacer pull antes**, mientras la compañera sube otro.

En `practica-git-companera`:

```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```

![6C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6C-p3.png?raw=true)

En `practica-git` (tu copia, sin haber hecho pull):

```bash
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```

**Deberías ver:** un error `rejected ... fetch first`. Git te protege de pisar el trabajo de otra persona.

![6.1C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6.1C-p3.png?raw=true)

Solución:

```bash
git pull --no-rebase
```

Como ambos agregaron líneas al final del mismo archivo, es probable que haya un **conflicto**. Resuélvelo como en la Parte B (conserva ambas tareas, borra las marcas), y luego:

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

![6.2C-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6.2C-p3.png?raw=true)

### Punto de control C
- En GitHub, el historial muestra los commits de ambas copias.

![PC-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PC-p3.png?raw=true)

- `pendientes.md` contiene la tarea de la compañera y la tuya.

![PC2-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PC2-p3.png?raw=true)

---

## Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

**Escenario:** quieres proponer un cambio a un proyecto que no es tuyo. No tienes permiso de escritura, así que haces un **fork** (tu propia copia en GitHub).

> Para practicar sin molestar a nadie, usa el repositorio de pruebas oficial de GitHub: <https://github.com/octocat/Spoon-Knife>. Está hecho para que la gente practique.

### Paso 1. Hacer el fork
1. Abre el repositorio en GitHub.
2. Haz clic en **Fork** (arriba a la derecha) → **Create fork**.

![1D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1D-p3.png?raw=true)

### Paso 2. Clonar *tu* fork

```bash
cd ..
git clone git@github.com:TU-USUARIO/Spoon-Knife.git
cd Spoon-Knife
```

![2D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/2D-p3.png?raw=true)

### Paso 3. Conectar el repositorio original como `upstream`

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

**Deberías ver:** `origin` (tu fork) y `upstream` (el original).

![3D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/3D-p3.png?raw=true)

### Paso 4. Crear una rama y hacer tu aporte

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

![4D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/4D-p3.png?raw=true)

### Paso 5. Abrir el Pull Request
1. En tu fork, haz clic en **Compare & pull request**.
2. Verifica que el destino sea el repositorio original (`octocat/Spoon-Knife`).
3. Escribe título y descripción, y haz clic en **Create pull request**.

> En este repositorio de práctica el PR normalmente no se fusiona, pero el proceso es idéntico al de un proyecto real. Puedes cerrarlo tú mismo cuando termines.

![5D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/5D-p3.png?raw=true)

### Paso 6. Mantener tu fork actualizado

```bash
git switch master
git fetch upstream
git merge upstream/master
git push
```

![6D-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/6D-p3.png?raw=true)

### Punto de control D
- Tu fork aparece en tu perfil de GitHub.
![PD-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PD-p3.png?raw=true)

- `git remote -v` muestra `origin` y `upstream`.
![PD2-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PD2-p3.png?raw=true)

- Tu Pull Request aparece en la pestaña *Pull requests* del repositorio original.
![PD4-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/PD4-p3.png?raw=true)

---

## Parte E. Etiquetas (tags) para marcar versiones

Las etiquetas señalan un commit importante, por ejemplo una versión publicada.

```bash
cd ../practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```

**Deberías ver:** `v1.0` en la lista y, en GitHub, dentro de *Releases / Tags*.

![1E-p3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/1E-p3.png?raw=true)

---

## Resumen de lo practicado

| Parte | Habilidades |
|---|---|
| **A** | Guardar y recuperar trabajo incompleto con `stash`. |
| **B** | Entender, resolver y finalizar un conflicto de fusión; `merge --abort`. |
| **C** | Trabajo entre dos copias: `fetch`, `pull`, `push` rechazado y su solución. |
| **D** | Fork, `upstream`, Pull Request a un proyecto ajeno. |
| **E** | Versionar con `tag`. |

## Nuevos comandos de esta práctica

| Comando | Descripción | Ejemplo |
|---|---|---|
| `git stash push -m` | Guarda cambios temporalmente con un nombre. | `git stash push -m "borrador"` |
| `git stash list` | Lista lo guardado en el stash. | `git stash list` |
| `git stash pop` | Recupera lo último guardado y lo quita del stash. | `git stash pop` |
| `git merge --abort` | Cancela una fusión con conflictos. | `git merge --abort` |
| `git log --graph` | Muestra el historial como gráfico de ramas. | `git log --oneline --graph` |
| `git fetch` | Descarga cambios del remoto sin aplicarlos. | `git fetch upstream` |
| `git tag -a` | Crea una etiqueta con mensaje. | `git tag -a v1.0 -m "Versión 1.0"` |

## Final

1. Crea una rama `final` y edita **tres archivos distintos** con un commit cada uno.
![F1](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F1.png?raw=true)
![F1-1](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F1-1.png?raw=true)

2. Provoca un conflicto con otra rama y resuélvelo.
![F2](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F2.png?raw=true)
![F2-1](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F2-1.png?raw=true)

3. Usa `git stash` en mitad del proceso para atender un cambio urgente en `master`.
![F3](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F3.png?raw=true)
![F3-1](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F3-1.png?raw=true)
![F3-2](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F3-2.png?raw=true)

4. Abre un Pull Request con todo el trabajo y fusiónalo.
![F4](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F4.png?raw=true)
![F4-1](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F4-1.png?raw=true)

5. Etiqueta el resultado como `v1.1` y súbelo a GitHub.
![F5](https://github.com/Javiery20/Practica-git/blob/master/capturas-P3/F5.png?raw=true)
___
---

## Anexo: Glosario de términos, comandos y herramientas

### 1. Conceptos y términos de Git y GitHub

* **Working tree (árbol de trabajo) y staging area (área de preparación):** el *working tree* es la carpeta local donde editas tus archivos; el *staging area* (o *index*) es la zona intermedia donde preparas con `git add` los cambios exactos que entrarán al próximo *commit*.
* **`HEAD`:** puntero o referencia que indica en qué *commit* y rama te encuentras posicionado actualmente en tu copia local. Cuando ocurre un conflicto de fusión, `<<<<<<< HEAD` marca los cambios de tu rama actual.
* **Conflicto de fusión (*merge conflict*):** ocurre cuando dos ramas modifican las mismas líneas de un archivo (o de formas incompatibles) y Git no puede decidir automáticamente cuál conservar. Se resuelve editando el archivo, eliminando las marcas `<<<<<<<`, `=======` y `>>>>>>>`, y confirmando con `git add` y `git commit`.
* **Fusión *Fast-forward*:** tipo de fusión en la que la rama destino no ha tenido *commits* nuevos desde que se creó la rama que se va a fusionar; Git simplemente avanza el puntero de la rama hasta el último *commit* de la otra sin crear un *commit* de fusión adicional.
* **Repositorio remoto, `origin` y `upstream`:** un repositorio remoto es la copia alojada en un servidor (como GitHub). Por convención, `origin` apunta a tu repositorio remoto principal (o tu *fork*), mientras que `upstream` suele usarse para apuntar al repositorio original del que hiciste el *fork*.
* **Fork:** copia personal de un repositorio ajeno dentro de tu cuenta de GitHub, útil para experimentar o proponer cambios sin tener permisos de escritura directos sobre el proyecto original.
* **Pull Request (PR):** solicitud formal en plataformas como GitHub para proponer que los cambios realizados en una rama o *fork* se revisen y fusionen dentro de otra rama o repositorio.
* **Tag (etiqueta):** marcador con nombre (como `v1.0` o `v1.1`) asignado a un *commit* específico, empleado habitualmente para identificar versiones o hitos relevantes del proyecto.

### 2. Comandos vistos en la práctica

* **`git stash push -m` / `git stash list` / `git stash pop`:** guardan temporalmente cambios no confirmados (*working tree* y *index*) para liberar el espacio de trabajo, listan lo almacenado en la pila de *stash* y recuperan el último *stash* aplicándolo y eliminándolo de la lista.
* **`git fetch`:** descarga desde el repositorio remoto las novedades (ramas, *commits*, etiquetas) pero **no** modifica tu *working tree* ni fusiona automáticamente tu rama local; permite inspeccionar qué hay remoto antes de integrarlo.
* **`git pull` y `git pull --no-rebase`:** `git pull` equivale en esencia a descargar cambios remotos e integrarlos en tu rama actual. Con `--no-rebase` se solicita explícitamente integrar mediante fusión (*merge*) en lugar de reescribir historial con *rebase*, generando un *commit* de fusión cuando hay divergencia.
* **`git push` / `git push -u origin <rama>` / `git push origin <tag>`:** envían tus *commits* locales o etiquetas al repositorio remoto; la opción `-u` (`--set-upstream`) vincula la rama local con su contraparte remota para facilitar futuros `git pull` y `git push`.
* **`git log --graph`:** muestra el historial de *commits* acompañado de un dibujo en texto de las bifurcaciones y fusiones entre ramas.
* **`git merge --abort`:** cancela un proceso de fusión que quedó detenido (por ejemplo, por conflictos) y devuelve el repositorio al estado previo al intento de *merge*.

### 3. Herramientas de terminal y entorno utilizadas

* **Git Bash y entorno `UCRT64`:** consola de línea de comandos en Windows (basada en MSYS2/MinGW) que permite ejecutar comandos de Git y utilidades tipo Unix; `UCRT64` identifica el entorno de paquetes compilados contra la librería en tiempo de ejecución Universal C Runtime (`ucrt`) de Windows.
* **`sed`:** editor de flujo en línea de comandos usado en la práctica para buscar y reemplazar texto (como sustituir la primera línea de un archivo) directamente desde la terminal.
* **`grep`:** utilidad de búsqueda de patrones de texto en archivos o directorios, útil por ejemplo para verificar si quedaron marcas de conflicto (`<<<<<<<`) sin resolver en el proyecto.
____

## Conclusión

La realización de esta práctica permitió consolidar los conceptos abordados y verificar su aplicación práctica mediante cada etapa y punto de control. Documentar el proceso con su respectiva evidencia visual facilita la revisión del trabajo y deja claro el funcionamiento esperado al cierre de la actividad.