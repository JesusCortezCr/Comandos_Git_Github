# 📘 Guía básica de comandos Git y GitHub

Esta guía resume los comandos **más importantes de Git y GitHub**, pensada para principiantes y para tenerla como **chuleta rápida** en tus proyectos.

---

## 1️⃣ Configuración inicial de Git (solo una vez)

Configura tu nombre y correo (quedan guardados de forma global):

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@email.com"
```

Ver configuración actual:

```bash
git config --global --list
```

Eliminar configuración:

```bash
git config --global --unset user.name
git config --global --unset user.email
```

---

## 2️⃣ Clonar un repositorio

Descarga un repositorio remoto a tu máquina:

```bash
git clone URL_DEL_REPOSITORIO
```

---

## 3️⃣ Iniciar un proyecto con Git

Inicializa Git en un proyecto local:

```bash
git init
```

Cambiar el nombre de la rama principal de `master` a `main`:

```bash
git branch -m main
```

---

## 4️⃣ Estado y ayuda

Ver el estado del repositorio:

```bash
git status
```

Ver ayuda de un comando:

```bash
git diff --help
git commit --help
```

---

## 5️⃣ Agregar archivos al staging area

Agregar un archivo específico:

```bash
git add archivo.txt
```

Agregar todos los archivos:

```bash
git add .
```

---

## 6️⃣ Crear commits

Guardar cambios en el historial:

```bash
git commit -m "Mensaje del commit"
```

🔹 **Buenas prácticas para commits**:

* Usa mensajes claros y cortos
* Escribe en presente: `Add login validation`
* Un commit = un cambio lógico

Ejemplos:

* `Fix login bug`
* `Add product controller`
* `Update README`

---

## 7️⃣ Ver historial de commits

```bash
git log
git log --oneline
git log --graph --all
```

---

## 8️⃣ Conectar con un repositorio remoto (GitHub)

Agregar repositorio remoto:

```bash
git remote add origin URL_DEL_REPOSITORIO
```

Ver repositorios remotos:

```bash
git remote -v
```

---

## 9️⃣ Subir cambios al repositorio remoto

Primera vez (establece la rama por defecto):

```bash
git push -u origin main
```

Subidas normales:

```bash
git push origin main
```

Forzar subida (⚠️ usar con cuidado):

```bash
git push -f origin main
```

---

## 🔟 Manejo de ramas

Ver ramas existentes:

```bash
git branch
```

Crear una rama nueva:

```bash
git branch nombre-rama
```

Cambiar a una rama existente:

```bash
git checkout nombre-rama
# o
git switch nombre-rama
```

Crear y cambiar a una nueva rama:

```bash
git switch -c nombre-rama
```

---

## 1️⃣1️⃣ Fusionar ramas (merge)

Ejemplo: mezclar `rama2` dentro de `rama1`

```bash
git switch rama1
git merge rama2
```

---

## 1️⃣2️⃣ Eliminar ramas

Eliminar rama local:

```bash
git branch -d nombre-rama
```

Eliminar rama remota:

```bash
git push origin --delete nombre-rama
```

---

## 1️⃣3️⃣ Subir una rama a GitHub

```bash
git push -u origin nombre-rama
```

---

## 1️⃣4️⃣ Comandos extra útiles

Descartar cambios en un archivo:

```bash
git checkout -- archivo.txt
```

Traer cambios del remoto:

```bash
git pull origin main
```

Ver diferencias entre cambios:

```bash
git diff
```

---

✨ **Tip final**: Git se aprende usándolo. No tengas miedo de equivocarte, casi todo se puede arreglar 😉
