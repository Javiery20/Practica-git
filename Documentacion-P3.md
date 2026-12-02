# Práctica 3: Conflictos de fusión, stash y colaboración

Esta práctica complementa las dos anteriores. Aquí verás situaciones que aparecen en el trabajo real: guardar cambios a medias con `stash`, resolver un **conflicto de fusión**, simular que **dos personas editan el mismo proyecto** y proponer cambios con **fork + Pull Request**.

**Objetivo:** aprender a manejar los problemas más comunes al colaborar y a no perder trabajo.
**Duración estimada:** 40-50 minutos.
**Requisito:** haber completado las Prácticas 1 y 2 (usaremos el repositorio `practica-git`).
**Comandos que usarás:** `stash`, `merge`, `clone`, `fetch`, `pull`, `push`, `log --graph`, `tag`.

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

**Deberías ver:** `nothing to commit, working tree clean`.

### Paso 2. Empezar un cambio sin terminarlo

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

**Deberías ver:** `pendientes.md` como *modified*.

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

### Paso 4. Atender la urgencia

```bash
git switch -c corrige-readme
echo "Autor: TU NOMBRE" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

### Paso 5. Recuperar tu borrador

```bash
git stash pop
git status
cat pendientes.md
```

**Deberías ver:** el cambio de `pendientes.md` de vuelta y `stash list` vacío.

Termina la tarea y guárdala:

```bash
git add .
git commit -m "Agrega tarea pendiente"
git push
```

### Punto de control A
- `git stash list` no muestra nada.
- `git log --oneline` incluye "Agrega autor al README" y "Agrega tarea pendiente".

---

## Parte B. Provocar y resolver un conflicto de fusión

**Escenario:** dos ramas modifican **la misma línea** del mismo archivo. Git no sabe cuál conservar y te pide decidir.

### Paso 1. Crear dos ramas que parten del mismo punto

```bash
git switch master
git switch -c version-a
```

Edita la primera línea de `pendientes.md`:

```bash
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```

Ahora la otra rama, también desde `master`:

```bash
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```

> `sed` reemplaza la línea 1 del archivo. Si prefieres, puedes abrir `pendientes.md` en tu editor y cambiar el título a mano en cada rama.

### Paso 2. Fusionar la primera rama (sin problema)

```bash
git switch master
git merge version-a
```

**Deberías ver:** una fusión limpia (*Fast-forward*).

### Paso 3. Fusionar la segunda rama (aquí aparece el conflicto)

```bash
git merge version-b
```

**Deberías ver:**

```
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```

### Paso 4. Entender las marcas del conflicto

```bash
git status
cat pendientes.md
```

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

### Paso 6. Finalizar la fusión

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
```

**Deberías ver:** un gráfico donde las ramas `version-a` y `version-b` se unen en un commit de fusión.

Limpia las ramas y sube el resultado:

```bash
git branch -d version-a version-b
git push
```

> **Si te asustas a mitad del conflicto:** `git merge --abort` cancela la fusión y regresa todo al estado anterior.

### Punto de control B
- `git status` indica `nothing to commit, working tree clean`.
- `grep -r "<<<<<<<" .` no devuelve resultados (no quedaron marcas).
- El historial muestra el commit "Resuelve conflicto de título en pendientes".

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

### Paso 2. La "compañera" hace un cambio y lo sube

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

### Paso 3. Tú todavía no tienes ese cambio

Regresa a tu carpeta original:

```bash
cd ../practica-git
git log --oneline -3
```

**Deberías ver:** que el commit de la compañera **no** aparece aún.

### Paso 4. Ver qué hay en el remoto antes de traerlo

```bash
git fetch
git log --oneline master..origin/master
```

**Deberías ver:** el commit "Compañera: agrega tarea de documentación". `fetch` descarga la información pero **no modifica** tus archivos.

### Paso 5. Traer los cambios

```bash
git pull
cat pendientes.md
```

**Deberías ver:** la tarea de tu compañera ya en tu archivo.

### Paso 6. Un `push` rechazado (muy común)

Ahora tú haces un cambio **sin hacer pull antes**, mientras la compañera sube otro.

En `practica-git-companera`:

```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```

En `practica-git` (tu copia, sin haber hecho pull):

```bash
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```

**Deberías ver:** un error `rejected ... fetch first`. Git te protege de pisar el trabajo de otra persona.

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

### Punto de control C
- En GitHub, el historial muestra los commits de ambas copias.
- `pendientes.md` contiene la tarea de la compañera y la tuya.

---

## Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

**Escenario:** quieres proponer un cambio a un proyecto que no es tuyo. No tienes permiso de escritura, así que haces un **fork** (tu propia copia en GitHub).

> Para practicar sin molestar a nadie, usa el repositorio de pruebas oficial de GitHub: <https://github.com/octocat/Spoon-Knife>. Está hecho para que la gente practique.

### Paso 1. Hacer el fork
1. Abre el repositorio en GitHub.
2. Haz clic en **Fork** (arriba a la derecha) → **Create fork**.

### Paso 2. Clonar *tu* fork

```bash
cd ..
git clone git@github.com:TU-USUARIO/Spoon-Knife.git
cd Spoon-Knife
```

### Paso 3. Conectar el repositorio original como `upstream`

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

**Deberías ver:** `origin` (tu fork) y `upstream` (el original).

### Paso 4. Crear una rama y hacer tu aporte

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

### Paso 5. Abrir el Pull Request
1. En tu fork, haz clic en **Compare & pull request**.
2. Verifica que el destino sea el repositorio original (`octocat/Spoon-Knife`).
3. Escribe título y descripción, y haz clic en **Create pull request**.

> En este repositorio de práctica el PR normalmente no se fusiona, pero el proceso es idéntico al de un proyecto real. Puedes cerrarlo tú mismo cuando termines.

### Paso 6. Mantener tu fork actualizado

```bash
git switch master
git fetch upstream
git merge upstream/master
git push
```

### Punto de control D
- Tu fork aparece en tu perfil de GitHub.
- `git remote -v` muestra `origin` y `upstream`.
- Tu Pull Request aparece en la pestaña *Pull requests* del repositorio original.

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
2. Provoca un conflicto con otra rama y resuélvelo.
3. Usa `git stash` en mitad del proceso para atender un cambio urgente en `master`.
4. Abre un Pull Request con todo el trabajo y fusiónalo.
5. Etiqueta el resultado como `v1.1` y súbelo a GitHub.