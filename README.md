# Sitio Web del Curso: Introducción a Large Language Models

Sitio web académico para el curso **Introducción a Large Language Models (LLMs)** - Proyecto I, Grupo 6012, Matemáticas Aplicadas, UNAM Facultad de Ciencias, Semestre 2026-2.

**Profesor:** Francisco Pérez Carbajal
**Ayudante:** Christian Gustavo Martínez Ramírez

---

## Descripción

Este repositorio contiene el sitio web del curso, construido con Jekyll y el tema Just the Docs, optimizado para documentación académica.

**Sitio en vivo:** [https://franciscomath.github.io/curso-llms-2026-2/](https://franciscomath.github.io/curso-llms-2026-2/)

---

## Características

- ✅ Navegación jerárquica por fases del curso
- ✅ Calendario completo semana por semana
- ✅ Lecturas organizadas con papers fundamentales
- ✅ Guías detalladas para proyectos
- ✅ Recursos técnicos y tutoriales
- ✅ Búsqueda en todo el sitio
- ✅ Diseño responsive (mobile-friendly)
- ✅ Colores institucionales UNAM

---

## Estructura del Sitio

```
/
├── index.md                # Página principal
├── calendario.md           # Calendario del curso
├── lecturas/              # Material de lectura por fases
│   ├── index.md
│   ├── fase1-fundamentos.md
│   ├── fase2-finetuning.md
│   ├── fase3-evaluacion.md
│   └── fase4-deployment.md
├── presentaciones/        # Guía de presentaciones
│   └── index.md
├── proyectos/            # Requisitos de proyectos
│   ├── index.md
│   ├── propuesta.md
│   ├── avances.md
│   └── proyecto-final.md
├── recursos/             # Recursos técnicos
│   ├── index.md
│   ├── herramientas.md
│   ├── notebooks.md
│   └── bibliografia.md
├── ayudantia/           # Material de ayudantía
│   └── index.md
├── assets/              # CSS, imágenes
│   └── css/
│       └── custom.scss
└── _config.yml          # Configuración Jekyll
```

---

## Desarrollo Local

### Requisitos

- Ruby 2.7+
- Bundler
- Jekyll 4.3+

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/franciscomath/curso-llms-2026-2.git
cd curso-llms-2026-2

# Instalar dependencias
bundle install
```

### Ejecutar localmente

```bash
# Servir el sitio en http://localhost:4000
bundle exec jekyll serve

# O con live reload
bundle exec jekyll serve --livereload
```

El sitio estará disponible en `http://localhost:4000/curso-llms-2026-2/`

---

## Deployment en GitHub Pages

### Configuración inicial

1. Crear repositorio en GitHub: `curso-llms-2026-2`
2. Subir código al repositorio
3. Ir a **Settings** → **Pages**
4. En **Source**, seleccionar:
   - Branch: `main`
   - Folder: `/ (root)`
5. Guardar

GitHub Pages construirá y publicará automáticamente el sitio en:
`https://franciscomath.github.io/curso-llms-2026-2/`

### Actualizar el sitio

```bash
# Editar archivos markdown
git add .
git commit -m "Actualizar contenido"
git push origin main
```

GitHub Pages se actualiza automáticamente en 1-2 minutos.

---

## Personalización

### Colores UNAM

Los colores institucionales están definidos en:
- `_sass/color_schemes/unam.scss`
- `assets/css/custom.scss`

Colores principales:
- Azul UNAM: `#003366`
- Dorado UNAM: `#FFD700`

### Configuración del sitio

Editar `_config.yml` para cambiar:
- Título del sitio
- URL base
- Enlaces auxiliares
- Configuración de búsqueda

---

## Agregar Contenido

### Nuevo archivo markdown

```markdown
---
layout: default
title: Título de la Página
nav_order: 3
description: "Descripción para SEO"
---

# Título Principal

Contenido aquí...
```

### Agregar página hija

```markdown
---
layout: default
title: Página Hija
parent: Página Padre
nav_order: 1
---

# Contenido
```

### Usar callouts

```markdown
{: .note }
> Esto es una nota

{: .warning }
> Esto es una advertencia

{: .highlight }
Esto es destacado
```

### Labels

```markdown
Obligatorio
{: .label .label-red }

Recomendado
{: .label .label-yellow }

Referencia
{: .label .label-blue }
```

---

## Contribuir

Si encuentras errores o tienes sugerencias:

1. Abre un [Issue](https://github.com/franciscomath/curso-llms-2026-2/issues)
2. O envía un Pull Request con correcciones

---

## Tecnologías

- [Jekyll](https://jekyllrb.com/) - Generador de sitios estáticos
- [Just the Docs](https://just-the-docs.github.io/just-the-docs/) - Tema de documentación
- [GitHub Pages](https://pages.github.com/) - Hosting gratuito
- [Markdown](https://www.markdownguide.org/) - Formato de contenido

---

## Licencia

Contenido del curso: © 2026 Facultad de Ciencias, UNAM. Contenido bajo licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Código del sitio: MIT License

---

## Contacto

**Profesor:** Francisco Pérez Carbajal
**Ayudante:** Christian Gustavo Martínez Ramírez
**Google Classroom:** Código `3orn6756`

---

## Recursos Adicionales

- [Documentación de Jekyll](https://jekyllrb.com/docs/)
- [Documentación de Just the Docs](https://just-the-docs.github.io/just-the-docs/)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Pages Docs](https://docs.github.com/en/pages)

---

**Universidad Nacional Autónoma de México**
**Facultad de Ciencias**
**Licenciatura en Matemáticas Aplicadas**
Semestre 2026-2
