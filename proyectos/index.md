---
layout: default
title: Proyectos
nav_order: 5
has_children: true
description: "Guías y requisitos para el proyecto del curso"
---

# Proyecto del Curso
{: .no_toc }

Desarrollo de un proyecto completo de investigación en Large Language Models.
{: .fs-6 .fw-300 }

---

## Descripción General

El proyecto es el componente principal del curso. Desarrollarás un trabajo de investigación aplicada **desde cero hasta deployment**, documentado con rigor académico.

{: .highlight }
**Modalidad:** Individual

**Peso total:** 80% de la calificación (30% proyecto final + 30% avances + 20% documentación)

---

## Componentes del Proyecto

### 1. [Propuesta de Proyecto](propuesta.md)
**Semana 4 - 21 de febrero**

Define tu problema, revisión de literatura y metodología propuesta.

[Ver Requisitos →](propuesta.md){: .btn .btn-primary }

### 2. [Avances del Proyecto](avances.md)
**Entregas en semanas 8, 12**

Implementación progresiva con experimentos y análisis.

[Ver Requisitos →](avances.md){: .btn .btn-primary }

### 3. [Proyecto Final](proyecto-final.md)
**Semana 16 - 21 de mayo**

Tesis completa (50-80 páginas), código, presentación y demo.

[Ver Requisitos →](proyecto-final.md){: .btn .btn-primary }

---

## Áreas de Proyecto Sugeridas

### Fine-tuning y Adaptación
- Fine-tuning de LLMs para tareas específicas (clasificación, NER, QA)
- Técnicas parameter-efficient (LoRA, adapters)
- Domain adaptation (medicina, legal, código)
- Multilingual adaptation

### Generación y Creatividad
- Story generation, poetry, diálogos
- Controlled generation con constraints
- Style transfer
- Data augmentation con LLMs

### Retrieval y RAG
- Retrieval-Augmented Generation
- Question answering sobre documentos
- Semantic search con embeddings
- Fact-checking y verificación

### Evaluación y Análisis
- Nuevas métricas de evaluación
- Análisis de sesgos y fairness
- Interpretabilidad y explicabilidad
- Robustness y adversarial attacks

### Aplicaciones Multimodales
- Vision-language models
- Text-to-image prompting
- Image captioning
- Visual question answering

### Optimización y Efficiency
- Model compression (pruning, distillation)
- Quantization techniques
- Efficient inference
- Low-resource training

{: .note }
> Estas son sugerencias. Puedes proponer tu propia idea si está relacionada con LLMs.

---

## Requisitos Generales

### Originalidad
- Tu proyecto debe tener un **componente novedoso**
- Puede ser: nuevo dataset, nueva aplicación, nueva metodología, nuevo análisis
- No es suficiente solo aplicar modelos existentes sin contribución

### Rigor Técnico
- Implementación completa y funcional
- Experimentos bien diseñados con controles adecuados
- Análisis estadístico de resultados
- Comparación con baselines

### Documentación
- Código bien organizado y comentado
- README detallado en GitHub
- Tesis con estructura académica
- Visualizaciones claras

---

## Timeline del Proyecto

| Fase | Semanas | Actividad Principal | Entregable |
|:-----|:--------|:-------------------|:-----------|
| **Fase 1** | 1-4 | Revisión de literatura y propuesta | Propuesta (21 Feb) |
| **Fase 2** | 5-8 | Implementación de baseline y fine-tuning | Baseline (21 Mar) |
| **Fase 3** | 9-12 | Evaluación y análisis | Evaluación (24 Abr) |
| **Fase 4** | 13-16 | Deployment y escritura de tesis | Proyecto Final (21 May) |

---

## Recursos

### Datasets
- [HuggingFace Datasets](https://huggingface.co/datasets)
- [Kaggle Datasets](https://www.kaggle.com/datasets)
- [Papers with Code Datasets](https://paperswithcode.com/datasets)

### Cómputo
- [Google Colab](https://colab.research.google.com/) (GPU gratis)
- [Kaggle Notebooks](https://www.kaggle.com/code) (30h/semana GPU)
- [Lightning AI](https://lightning.ai/) (22 GPU hours/mes gratis)

### Modelos Base
- [HuggingFace Models](https://huggingface.co/models)
- LLaMA 2/3, Mistral, Phi, Gemma (open-source)

---

## Ejemplos de Proyectos (Referencia)

### Ejemplo 1: Fine-tuning para Análisis de Sentimientos en Reviews de Productos

**Problema:** Clasificación de polaridad y aspectos en reviews españolas

**Metodología:**
- Dataset: 50k reviews de Amazon México
- Modelo base: BETO (BERT en español)
- Fine-tuning con LoRA
- Evaluación: Accuracy, F1, análisis de sesgos

**Contribución:** Análisis de performance en coloquialismos mexicanos

### Ejemplo 2: RAG para Asistente de Documentación Técnica

**Problema:** QA sobre documentación de librerías de Python

**Metodología:**
- Dataset: Docs de PyTorch, HuggingFace, NumPy
- Embeddings con Sentence-BERT
- LLM: Mistral-7B con prompting
- Evaluación: Exactitud de respuestas, retrieval precision

**Contribución:** Comparación de estrategias de chunking

### Ejemplo 3: Análisis de Sesgos de Género en LLMs en Español

**Problema:** Detección de sesgos ocupacionales y estereotipos

**Metodología:**
- Modelos: GPT-3.5, LLaMA-2, BLOOM
- Prompts diseñados para elicitar sesgos
- Métricas: Association tests, embedding bias
- Análisis cualitativo y cuantitativo

**Contribución:** Primer estudio comparativo en español

---

## Asesorías

**Horario de consultas con el profesor:**
- Durante clase (preguntas rápidas)
- Por Google Classroom (mensajes directos)
- Sesiones dedicadas en semanas 4, 8, 12, 15

**Ayudantía:**
- Soporte técnico de implementación
- Revisión de código
- Ver [Sección de Ayudantía](../ayudantia/)

---

## FAQ

**¿Puedo cambiar mi proyecto después de la propuesta?**
Solo con aprobación del profesor y justificación sólida. Cambios menores son aceptables.

**¿Puedo trabajar en equipo?**
No, los proyectos son individuales. Puedes discutir ideas con compañeros, pero la implementación debe ser tuya.

**¿Necesito acceso a GPUs potentes?**
No necesariamente. Puedes usar modelos pequeños (7B) o técnicas como QLoRA. Hay opciones gratuitas (Colab, Kaggle).

**¿Puedo usar modelos propietarios (GPT-4, Claude)?**
Sí, pero tu proyecto debe tener acceso reproducible. Considera costos y limitaciones.

**¿Qué tan larga debe ser la tesis?**
50-80 páginas es lo estándar. La calidad importa más que la cantidad.

---

[Ver Guía de Propuesta →](propuesta.md){: .btn .btn-purple }
