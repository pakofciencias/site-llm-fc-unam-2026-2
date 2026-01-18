# Guía de Inicio Rápido

Esta guía te ayudará a poner en marcha el sitio web del curso en minutos.

---

## Opción 1: Probar Localmente (Desarrollo)

### Requisitos previos

- Ruby 2.7+ instalado
- Bundler instalado

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/franciscomath/curso-llms-2026-2.git
cd curso-llms-2026-2

# 2. Instalar dependencias
bundle install

# 3. Ejecutar servidor local
bundle exec jekyll serve --livereload

# 4. Abrir en navegador
# http://localhost:4000/curso-llms-2026-2/
```

¡Listo! El sitio estará corriendo en tu máquina local.

---

## Opción 2: Deployar en GitHub Pages

### Pasos

1. **Crear repositorio en GitHub**
   - Nombre: `curso-llms-2026-2` (o el que prefieras)
   - Puede ser público o privado

2. **Subir el código**
   ```bash
   cd pagina_curso
   git init
   git add .
   git commit -m "Initial commit: sitio web del curso LLMs"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/curso-llms-2026-2.git
   git push -u origin main
   ```

3. **Configurar GitHub Pages**
   - Ve a **Settings** → **Pages**
   - En **Source**, selecciona:
     - Branch: `main`
     - Folder: `/ (root)`
   - Click en **Save**

4. **Esperar 1-2 minutos**
   - GitHub construirá el sitio automáticamente
   - Verás un mensaje: "Your site is published at https://TU-USUARIO.github.io/curso-llms-2026-2/"

5. **Actualizar URL en _config.yml**
   ```yaml
   url: "https://TU-USUARIO.github.io"
   baseurl: "/curso-llms-2026-2"
   ```
   - Commit y push los cambios

¡El sitio está en vivo!

---

## Personalizar el Sitio

### Cambiar información del curso

Editar [`_config.yml`](_config.yml):

```yaml
title: "Tu Título"
description: "Tu descripción"
url: "https://tu-usuario.github.io"
baseurl: "/tu-repo"
```

### Actualizar página principal

Editar [`index.md`](index.md) con la información de tu curso.

### Agregar contenido

Simplemente edita los archivos `.md` en las carpetas correspondientes:
- `lecturas/` - Material de lectura
- `proyectos/` - Guías de proyectos
- `recursos/` - Recursos técnicos
- etc.

### Personalizar colores

Editar [`_sass/color_schemes/unam.scss`](_sass/color_schemes/unam.scss):

```scss
$unam-azul: #003366;  // Cambia este color
$unam-dorado: #FFD700; // Y este también
```

---

## Actualizar el Sitio

Después del deployment inicial, actualizar es muy simple:

```bash
# 1. Editar archivos markdown
# 2. Commit y push
git add .
git commit -m "Actualizar contenido"
git push

# GitHub Pages se actualiza automáticamente en 1-2 minutos
```

---

## Verificar que Funciona

### Tests básicos

1. **Navegación:** Todos los enlaces funcionan
2. **Búsqueda:** La búsqueda encuentra contenido
3. **Responsive:** Se ve bien en móvil
4. **Markdown:** Tablas, código, callouts se renderizan correctamente

### Checklist pre-lanzamiento

- [ ] URLs actualizadas en `_config.yml`
- [ ] Información del curso correcta en `index.md`
- [ ] Calendario con fechas del semestre
- [ ] Enlaces a Google Classroom funcionando
- [ ] Logo de UNAM agregado (opcional)
- [ ] Footer con información de contacto

---

## Troubleshooting

### "Page build failed"

- Verifica la sintaxis YAML en el frontmatter de los archivos `.md`
- Revisa que no haya caracteres especiales sin escapar
- Mira los logs en **Settings** → **Pages** en GitHub

### Estilos no se aplican

- Asegúrate de que `custom.scss` tenga el frontmatter `---` al inicio
- Verifica que `color_scheme: unam` esté en `_config.yml`
- Limpia el caché: `bundle exec jekyll clean`

### El sitio se ve diferente localmente vs GitHub Pages

- GitHub Pages usa Jekyll 3.9.x (puede ser diferente de tu versión local)
- Usa `github-pages` gem para emular el entorno de GitHub:
  ```bash
  bundle exec jekyll serve
  ```

---

## Recursos

- [Jekyll Docs](https://jekyllrb.com/docs/)
- [Just the Docs Theme](https://just-the-docs.github.io/just-the-docs/)
- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [Markdown Guide](https://www.markdownguide.org/)

---

## Siguientes Pasos

1. ✅ Sitio funcionando localmente o en GitHub Pages
2. 📝 Personalizar contenido para tu curso
3. 📚 Agregar lecturas y materiales
4. 📊 Completar el calendario
5. 🎨 Agregar logo y assets visuales
6. 📢 Compartir URL con estudiantes

---

¡Éxito con tu curso! 🚀
