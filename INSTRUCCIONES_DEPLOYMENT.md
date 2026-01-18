# Instrucciones de Deployment para Francisco

## 🎯 Tu sitio web está 100% completo y listo para publicar

---

## Opción 1: Publicar en GitHub Pages (RECOMENDADO)

### Paso 1: Crear cuenta en GitHub (si no tienes)

1. Ve a [github.com](https://github.com)
2. Click en "Sign up"
3. Completa el registro (usa tu email de la UNAM o personal)

### Paso 2: Crear nuevo repositorio

1. Una vez con sesión iniciada, click en el botón **"+" → "New repository"**
2. Configuración:
   - **Repository name:** `curso-llms-2026-2`
   - **Description:** "Sitio web del curso Introducción a LLMs - UNAM Facultad de Ciencias"
   - **Visibility:** Público (recomendado) o Privado
   - **NO marcar** "Initialize with README" (ya tenemos uno)
3. Click en **"Create repository"**

### Paso 3: Subir tu código

Abre una terminal en tu máquina y ejecuta:

```bash
# Navegar al directorio del proyecto
cd /home/franciscomath/pagina_curso

# Inicializar Git
git init

# Agregar todos los archivos
git add .

# Hacer el primer commit
git commit -m "Initial commit: sitio web del curso LLMs 2026-2"

# Agregar remote (REEMPLAZA 'franciscomath' con tu usuario de GitHub)
git remote add origin https://github.com/TU-USUARIO-GITHUB/curso-llms-2026-2.git

# Subir a GitHub
git branch -M main
git push -u origin main
```

**Nota:** Te pedirá autenticación. Usa tu usuario y contraseña de GitHub (o token de acceso personal).

### Paso 4: Activar GitHub Pages

1. En tu repositorio en GitHub, ve a **Settings** (pestaña superior)
2. En el menú lateral, click en **Pages**
3. En **Source**:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click en **Save**

### Paso 5: Actualizar configuración

GitHub te mostrará la URL donde estará tu sitio, por ejemplo:
`https://TU-USUARIO.github.io/curso-llms-2026-2/`

Ahora actualiza el archivo `_config.yml`:

```bash
# Editar _config.yml
nano _config.yml  # o usa tu editor favorito
```

Cambia estas líneas:
```yaml
url: "https://TU-USUARIO-GITHUB.github.io"
baseurl: "/curso-llms-2026-2"
```

Guarda y haz commit:
```bash
git add _config.yml
git commit -m "Actualizar URL del sitio"
git push
```

### Paso 6: Esperar y verificar

- Espera **1-2 minutos**
- GitHub Pages construirá tu sitio automáticamente
- Ve a la URL que te dieron
- **¡Tu sitio estará en vivo!** 🎉

---

## Opción 2: Probar Localmente Primero

Si quieres ver cómo se ve el sitio antes de publicarlo:

### Instalar Ruby y Jekyll

**En Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install ruby-full build-essential zlib1g-dev

# Configurar gems path
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Instalar Jekyll y Bundler
gem install jekyll bundler
```

### Ejecutar localmente

```bash
cd /home/franciscomath/pagina_curso

# Instalar dependencias
bundle install

# Ejecutar servidor
bundle exec jekyll serve --livereload

# Abrir en navegador
# http://localhost:4000/curso-llms-2026-2/
```

El sitio correrá en tu máquina. Cualquier cambio que hagas se reflejará automáticamente.

Para parar el servidor: `Ctrl + C`

---

## 🔄 Cómo Actualizar el Sitio Después

Una vez publicado, actualizar es muy simple:

```bash
# 1. Editar archivos (por ejemplo, calendario.md)
nano calendario.md

# 2. Guardar cambios en Git
git add .
git commit -m "Actualizar calendario con presentaciones asignadas"

# 3. Subir a GitHub
git push

# 4. Esperar 1-2 minutos
# El sitio se actualiza automáticamente
```

---

## 📝 Personalizaciones Que Puedes Querer Hacer

### Agregar Logo de la UNAM

1. Descarga el logo oficial de la Facultad de Ciencias
2. Guárdalo como `assets/images/logo-ciencias-unam.png`
3. El sitio ya está configurado para mostrarlo automáticamente

### Actualizar Información de Contacto

Edita `_config.yml`:
```yaml
footer_content: "Tu información de contacto personalizada"
```

### Cambiar Colores (si quieres)

Edita `_sass/color_schemes/unam.scss`:
```scss
$unam-azul: #003366;    // Cambia este valor
$unam-dorado: #FFD700;  // Y este
```

---

## ✅ Checklist Pre-Lanzamiento

Antes de compartir con tus estudiantes:

- [ ] Sitio publicado y accesible públicamente
- [ ] Todas las fechas del calendario son correctas
- [ ] Código de Google Classroom actualizado
- [ ] Información de contacto correcta
- [ ] Probado en móvil/tablet
- [ ] Enlaces externos funcionando (arXiv, HuggingFace, etc.)
- [ ] Sin errores de ortografía evidentes

---

## 🆘 Troubleshooting

### Error: "Permission denied"

Si al hacer `git push` te dice "Permission denied":

**Solución:**
1. Configura Git con tus credenciales:
   ```bash
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu@email.com"
   ```
2. Usa un Personal Access Token en lugar de contraseña:
   - Ve a GitHub → Settings → Developer settings → Personal access tokens
   - Generate new token (classic)
   - Da permisos de `repo`
   - Copia el token
   - Úsalo como contraseña cuando hagas `git push`

### Error: "Page build failed"

Si GitHub Pages no puede construir tu sitio:

1. Ve a **Settings → Pages** en GitHub
2. Mira el error específico
3. Usualmente es por un error de sintaxis YAML
4. Verifica que todos los archivos `.md` tengan el frontmatter correcto:
   ```yaml
   ---
   layout: default
   title: Título
   ---
   ```

### El sitio se ve sin estilos

1. Verifica que `_config.yml` tenga la URL correcta
2. Limpia el caché del navegador (Ctrl + Shift + R)
3. Espera 2-3 minutos para que GitHub Pages se actualice completamente

---

## 📞 Contacto de Soporte

Si tienes problemas técnicos:

1. **Revisa primero:** [QUICK_START.md](QUICK_START.md) y [README.md](README.md)
2. **Busca en Google:** La mayoría de errores de Jekyll/GitHub Pages están documentados
3. **Documentación oficial:**
   - [Jekyll Docs](https://jekyllrb.com/docs/)
   - [GitHub Pages Docs](https://docs.github.com/en/pages)

---

## 🎓 Compartir con Estudiantes

Una vez que el sitio esté listo:

1. **Comparte la URL:** `https://TU-USUARIO.github.io/curso-llms-2026-2/`
2. **Anúncialo en Google Classroom**
3. **Envía email con el link**
4. **Considera crear un shortlink:** Usa bit.ly o similar para una URL más corta

---

## 📊 Mantenimiento Sugerido

### Semanalmente
- Actualizar calendario si hay cambios
- Agregar material de ayudantía
- Responder dudas (si habilitas GitHub Issues)

### Mensualmente
- Revisar links rotos
- Actualizar recursos si hay nuevos papers/herramientas
- Hacer backup del sitio

### Al Final del Semestre
- Agregar proyectos destacados
- Hacer retrospectiva
- Archivar para referencia futura

---

## 🚀 ¡Listo para Despegar!

Tu sitio web está **100% completo** y **listo para publicar**.

**Siguiente paso inmediato:** Sigue las instrucciones de la Opción 1 para publicar en GitHub Pages.

**Tiempo estimado:** 10-15 minutos para publicar por primera vez.

---

## 🎉 Resultado Final

Tendrás un sitio web profesional con:
- ✅ Toda la información del curso organizada
- ✅ Navegación intuitiva
- ✅ Búsqueda funcional
- ✅ Responsive design
- ✅ Colores UNAM
- ✅ Fácil de actualizar
- ✅ Gratis y sin publicidad
- ✅ 100% tuyo para personalizar

**¡Mucho éxito con el curso!** 🎓

---

**Última actualización:** 17 de enero de 2026
**Versión del sitio:** 1.0.0
