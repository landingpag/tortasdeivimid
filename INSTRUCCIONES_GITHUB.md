# 📤 Instrucciones para Subir a GitHub

## Paso 1: Crear repositorio en GitHub

1. Ve a [github.com](https://github.com)
2. Haz clic en el **+** (arriba a la derecha)
3. Selecciona **New repository**
4. Nombre: `tortas-del-deivi` (o tu preferencia)
5. Descripción: "Sitio web para Tortas del Deivi"
6. Selecciona **Public** para que sea visible
7. **NO** marques "Initialize with README" (ya tenemos uno)
8. Haz clic en **Create repository**

## Paso 2: Subir los archivos (desde Terminal)

```bash
# Abre Terminal y ve a la carpeta
cd ~/Desktop/"DEVIS WEB"

# Inicializa el repositorio
git init

# Agrega todos los archivos
git add .

# Crea el primer commit
git commit -m "Initial commit: Sitio web Tortas del Deivi"

# Configura la rama principal
git branch -M main

# Agrega el repositorio remoto (reemplaza TU-USUARIO y TU-REPO)
git remote add origin https://github.com/TU-USUARIO/tortas-del-deivi.git

# Sube los archivos
git push -u origin main
```

## Paso 3: Habilitar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings**
3. En el menú lateral, selecciona **Pages**
4. En "Source", selecciona **Deploy from a branch**
5. En la rama, selecciona **main**
6. En la carpeta, selecciona **/ (root)**
7. Haz clic en **Save**

## ✅ ¡Listo!

Tu sitio estará disponible en:
```
https://TU-USUARIO.github.io/tortas-del-deivi/
```

## 📝 Notas

- El sitio se actualiza automáticamente cuando haces push
- Las imágenes están optimizadas
- El .gitignore excluye archivos innecesarios
- Es totalmente responsivo (mobile, tablet, desktop)

## 🔗 Enlaces útiles

- [Documentación de GitHub Pages](https://docs.github.com/es/pages)
- [Git Básico](https://git-scm.com/book/es/v2)
- [Troubleshooting GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/troubleshooting-common-issues-with-github-pages)

---

¡Listo para publicar! 🚀
