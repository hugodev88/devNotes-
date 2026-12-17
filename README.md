# 🚀 Complete Git & GitHub Master Cheatsheet

> Guía de referencia rápida desde la configuración inicial y creación de *snapshots*, hasta estrategias de *merge*, *interactive rebase*, `fixup` y reescritura de historial.

---

## 📑 Tabla de Contenidos
1. [Herramientas y Configuración Inicial](#chapter-1-tools--initial-configuration)
2. [Creación de Snapshots (Flujo Básico)](#chapter-2-creating-snapshots-basic-workflow)
3. [Historial, Viajes en el Tiempo y Depuración](#chapter-3-browsing-history-time-travel--debugging)
4. [Ramas, Stashing y Todos los Tipos de Merge](#chapter-4-branching-stashing--all-merge-types)
5. [Colaboración y Flujos en GitHub](#chapter-5-collaboration--github-workflows)
6. [Reescritura de Historial, Interactive Rebase y Fixup](#chapter-6-rewriting-history-interactive-rebase--fixup)

---

## Chapter 1: Tools & Initial Configuration

### 1.1 Ways to Use Git
* **Command Line (CLI):** La forma más rápida y completa (Terminal / PowerShell + `posh-git` para ver el estado de ramas y *stash*).
* **Code Editors & IDEs:** Control de código fuente integrado o extensiones como **GitLens** en VS Code.
* **Graphical User Interfaces (GUIs):** **GitKraken** (recomendado), Git GUI o Sourcetree.

### 1.2 Configuration Levels & Setup
* `--system`: Aplica a todos los usuarios del equipo.
* `--global`: Aplica a todos los repositorios del usuario actual.
* `--local`: Aplica únicamente al repositorio actual.

```bash
# Verificar versión instalada
git --version

# Configurar identidad
git config --global user.name "Jane Doe"
git config --global user.email "jane.doe@example.com"

# Configurar VS Code como editor por defecto y abrir configuración global
git config --global core.editor "code --wait"
git config --global -e

# Saltos de línea: Windows (\r\n) vs macOS/Linux (\n)
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # macOS y Linux

# Ayuda sobre comandos de configuración
git config --help
git config --h
```

---

## Chapter 2: Creating Snapshots (Basic Workflow)

### 2.1 Repositories, Staging & Committing
```bash
# Inicializar repositorio y ver carpeta oculta .git
git init
ls -Force        # Windows PowerShell
ls -a            # macOS / Linux

# Eliminar el seguimiento de Git por completo
rmdir /s /q .git # Windows CMD
rm -rf .git      # macOS / Linux

# Estado, Staging y Commits
git status
git status -s                    # Vista corta y compacta
git add <file>                   # Agregar archivo específico al staging area
git add .                        # Agregar todos los cambios
git commit -m "Initial commit"   # Commit con mensaje en línea
git commit                       # Abrir editor para escribir mensaje detallado
git commit -am "Fix signup bug"  # Stage y commit de archivos ya rastreados
```

### 2.2 Moving, Deleting, Ignoring & Diffing
```bash
# Mover o eliminar archivos en disco y staging area al mismo tiempo
git mv old.txt new.txt
git rm file.txt

# Dejar de rastrear un archivo/carpeta subido por error sin borrarlo del disco
git rm --cached -r bin/

# Ignorar archivos/carpetas usando .gitignore
echo logs/ > .gitignore
git add .gitignore
git commit -m "Add gitignore"

# Ver diferencias (unstaged y staged)
git diff                         # Directorio de trabajo vs Staging area
git diff --staged                # Staging area vs Último commit

# Configurar VS Code como herramienta visual de Diff
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff "$LOCAL" "$REMOTE"'
git difftool
```

---

## Chapter 3: Browsing History, Time Travel & Debugging

### 3.1 Viewing & Filtering Logs
```bash
# Ver historial de commits
git log
git log --oneline
git log --oneline --reverse
git log --oneline --all          # Ver commits de todas las ramas

# Filtrar por autor, formato o archivo específico
git log --oneline --author="Jane"
git log --pretty=format:"%h - %an, %ar : %s"
git log -- file.txt              # Historial de un solo archivo

# Inspeccionar commits y objetos (commits, trees, blobs)
git show HEAD~1
git show HEAD~1 --name-status    # Listar archivos modificados y su estado
git show HEAD~1:file.txt         # Ver el contenido de un archivo en un commit pasado
git ls-tree HEAD~1               # Inspeccionar el árbol de directorios del commit
git diff HEAD~2 HEAD --name-status
```

### 3.2 Restoring Files, Blaming, Bisect & Tags
```bash
# Inspeccionar un commit pasado temporalmente (Detached HEAD)
git checkout dad47
git checkout master              # Regresar al último commit de master

# Restaurar un archivo desde un commit anterior o recuperar uno borrado
git restore --source=HEAD~1 file1.js
git checkout <commit-hash> -- file.txt
git commit -m "Restore file.txt"

# Autoría línea por línea y resumen de contribuidores
git blame toc.txt
git shortlog -n

# Búsqueda binaria para encontrar el commit que introdujo un bug
git bisect start
git bisect bad                   # El commit actual tiene el error
git bisect good adei9304         # Último commit conocido que funcionaba
# (Prueba cada commit intermedio y marca 'git bisect good' o 'git bisect bad')
git bisect reset                 # Salir del modo bisect al terminar

# Etiquetas (Tags) y Alias personalizados
git tag v1.0 0f5606d
git tag -a v1.1 -m "My version 1.1"
git config --global alias.unstage "restore --staged ."
```

---

## Chapter 4: Branching, Stashing & All Merge Types

### 4.1 Branch Management & Stashing
```bash
# Crear, cambiar e inspeccionar ramas
git branch bugfix
git switch bugfix
git switch -c bugfix/login-form  # Crear y cambiar de rama en un comando
git diff master..bugfix/login-form
git branch --merged              # Ramas ya fusionadas en la rama actual
git branch --no-merged           # Ramas con cambios aún sin fusionar
git branch -d feature/password   # Eliminar rama fusionada (-D para forzar borrado)

# Guardar trabajo temporal sin hacer commit (Stash)
git stash push -a -m "WIP login" # Incluye archivos rastreados, sin rastrear e ignorados
git stash list
git stash show 1
git stash apply 1                # Aplicar sin borrar de la lista de stash
git stash pop 1                  # Aplicar y eliminar de la lista de stash
git stash drop 1
git stash clear
```

### 4.2 Complete Guide to Merge Types in Git

| Merge Type | Command | How It Works & When to Use |
| :--- | :--- | :--- |
| **1. Fast-Forward (FF)** | `git merge bugfix/login` | Ocurre cuando la rama destino (`master`) no tiene commits nuevos desde que se creó la rama. Git solo mueve el puntero hacia adelante sin crear un *merge commit*. |
| **2. 3-Way Merge (True Merge)** | `git merge feature/auth` | Ocurre automáticamente cuando ambas ramas tienen commits divergentes. Combina tres *snapshots* (ancestro común + puntas de ambas ramas) y crea un **merge commit**. |
| **3. No Fast-Forward (`--no-ff`)** | `git merge --no-ff bugfix/login` | Fuerza un *merge commit* de 3 vías incluso si es posible hacer *fast-forward*, conservando la historia exacta de la rama. *(Global: `git config --global merge.ff false`)*. |
| **4. Squash Merge** | `git merge --squash bugfix/photo`<br>`git commit -m "Add photo"` | Agrupa todos los commits de la rama en un solo cambio preparado en `master` para mantener un historial lineal. Elimina la rama después con `git branch -D`. |
| **5. Rebase + Fast-Forward** | `git switch feature`<br>`git rebase master`<br>`git switch master`<br>`git merge feature` | Reaplica los commits de la rama sobre el último commit de `master` y luego ejecuta un *fast-forward* limpio sin *merge commits*. |
| **6. Octopus Merge** | `git merge branchA branchB branchC` | Fusiona tres o más ramas simultáneamente en un solo commit. Se usa para integrar múltiples ramas terminadas sin conflictos. |

### 4.3 Resolving Conflicts & Undoing Merges
* **Tipos comunes de conflictos:** Ambas ramas modificaron la misma línea (*Change/Change*), una modificó un archivo y otra lo borró (*Change/Delete*), o ambas crearon un archivo con el mismo nombre (*Add/Add*).

```bash
# Configurar y ejecutar herramienta visual de Merge (P4Merge)
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"
git mergetool

# Cancelar un merge en curso si hay conflictos
git merge --abort

# Deshacer un merge ya completado
git reset --hard HEAD~1          # Solo si el merge es local (reescribe historial)
git revert -m 1 HEAD             # Seguro para merges públicos (-m 1 conserva la rama principal)
```

### 4.4 Cherry-Picking
```bash
# Traer un commit específico de otra rama hacia la rama actual
git cherry-pick c056bde

# Copiar un archivo específico desde otra rama sin hacer merge
git restore --source=feature/shopping-cart toc.txt
```

---

## Chapter 5: Collaboration & GitHub Workflows

```bash
# Clonar, descargar y subir cambios
git clone https://github.com/username/project-repo.git
git fetch origin                 # Descargar cambios remotos sin fusionar
git merge origin/main            # Fusionar cambios descargados
git pull                         # Fetch + Merge en one step
git push                         # Subir commits locales al remoto

# Etiquetas y ramas remotas
git push origin v1.0
git push origin --delete v1.0
git push -u origin feature/change-password   # Subir rama nueva y vincular seguimiento
git branch -r                    # Ver ramas remotas
git branch -vv                   # Ver ramas locales y estado de seguimiento
git push -d origin feature/change-password   # Eliminar rama remota
git remote prune origin          # Limpiar referencias a ramas remotas borradas

# Sincronizar un repositorio Forkeado (Integration Manager Workflow)
git remote add base <original-repo-url>
git remote rename base upstream
git fetch upstream
git switch main
git merge upstream/main
git push

# Guardar credenciales temporalmente en caché
git config --global credential.helper cache
```

---

## Chapter 6: Rewriting History, Interactive Rebase & Fixup

> [!CAUTION]
> **The Golden Rule of History Rewriting:** Nunca reescribas commits (`amend`, `rebase`, `reset`) que ya hayan sido enviados (`push`) a un repositorio público o compartido. Úsalos únicamente en commits locales.

### 6.1 Amending the Last Commit
```bash
# Editar el mensaje del último commit o agregarle archivos olvidados
git add forgotten-file.txt
git commit --amend -m "Updated commit message"

# Agregar archivos preparados al último commit sin cambiar su mensaje
git commit --amend --no-edit
```

### 6.2 Interactive Rebase (`git rebase -i`) Commands
Ejecuta `git rebase -i HEAD~4` para abrir el editor interactivo con los últimos 4 commits y cambia la palabra clave antes del hash según lo que necesites:

| Action | Short | Effect on Commit History |
| :--- | :--- | :--- |
| `pick` | `p` | Conserva el commit tal como está sin cambios. |
| `reword` | `r` | Conserva los cambios del commit, pero hace una pausa para editar su mensaje. |
| `edit` | `e` | Pausa el *rebase* en ese commit para modificar archivos, hacer *amend* o dividirlo en varios commits (`git rebase --continue` al terminar). |
| `squash` | `s` | Fusiona este commit con el commit anterior (arriba) y combina ambos mensajes. |
| `fixup` | `f` | Fusiona este commit con el commit anterior (arriba) y **descarta** automáticamente el mensaje de este commit. |
| `drop` | `d` | Elimina el commit y sus cambios por completo del historial. |

### 6.3 Automated Fixup Workflow (`--fixup` & `--autosquash`)
Cuando detectas un error o detalle que pertenece a un commit local anterior (por ejemplo, `a1b2c3d`), puedes corregirlo directamente sin reordenar manualmente:

```bash
# 1. Prepara la corrección y crea un commit fixup apuntando al commit original
git add fixed-file.js
git commit --fixup a1b2c3d
# Git crea un commit con el título: "fixup! <mensaje original de a1b2c3d>"

# 2. Reordena y fusiona automáticamente el fixup dentro de a1b2c3d
git rebase -i --autosquash a1b2c3d~1

# Consejo: Activa autosquash de forma permanente
git config --global rebase.autoSquash true
```

### 6.4 Reset, Revert & Reflog Recovery
```bash
# Deshacer commits locales con git reset
git reset --soft HEAD~1          # Deshace el commit; deja los cambios en staging
git reset --mixed HEAD~1         # Deshace el commit; deja los cambios sin staging (por defecto)
git reset --hard HEAD~1          # Deshace el commit; borra permanentemente los cambios

# Deshacer un commit público de forma segura creando un commit inverso
git revert <commit-hash>
git revert --no-commit HEAD~2..HEAD  # Revertir varios commits en uno solo

# Recuperar commits "perdidos" o deshacer un reset --hard por error con Reflog
git reflog                       # Ver historial cronológico de todos los movimientos de HEAD
git reset --hard HEAD@{1}        # Restaurar HEAD a su estado exacto anterior
```
