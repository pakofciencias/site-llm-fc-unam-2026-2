---
layout: default
title: "Fase 4: Deployment"
parent: Lecturas
nav_order: 4
description: "Lecturas de la Fase 4: Deployment y Documentación (Semanas 13-16)"
---

# Fase 4: Deployment y Documentación
{: .no_toc }

Semanas 13-16
{: .label .label-red }

Optimización, deployment, APIs y documentación técnica completa.
{: .fs-6 .fw-300 }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivos de Aprendizaje

- ✅ Optimizar modelos para producción (quantización, pruning)
- ✅ Implementar APIs de inferencia
- ✅ Deployar modelos en la nube
- ✅ Escribir documentación técnica completa (tesis)
- ✅ Presentar proyecto final

---

## Papers Fundamentales

### Optimización de Modelos

**DistilBERT**
- Sanh et al. (2019) - [arXiv:1910.01108](https://arxiv.org/abs/1910.01108)
- Destilación de conocimiento

**8-bit Optimizers**
- Dettmers et al. (2022) - [arXiv:2110.02861](https://arxiv.org/abs/2110.02861)
- Quantización para training

**GPTQ: Accurate Post-Training Quantization**
- Frantar et al. (2023) - [arXiv:2210.17323](https://arxiv.org/abs/2210.17323)
- Quantización post-training

---

### Inference Optimization

**Flash Attention**
- Dao et al. (2022) - [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)
- Atención eficiente en memoria

**PagedAttention (vLLM)**
- Kwon et al. (2023) - [arXiv:2309.06180](https://arxiv.org/abs/2309.06180)
- Sistema de serving de LLMs

---

## Herramientas de Deployment

### Inference Frameworks
- **vLLM:** [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)
- **Text Generation Inference:** [github.com/huggingface/text-generation-inference](https://github.com/huggingface/text-generation-inference)
- **TensorRT-LLM:** [github.com/NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)

### APIs
```python
from fastapi import FastAPI
from transformers import pipeline

app = FastAPI()
generator = pipeline("text-generation", model="gpt2")

@app.post("/generate")
async def generate(prompt: str, max_length: int = 50):
    result = generator(prompt, max_length=max_length)
    return {"generated_text": result[0]["generated_text"]}
```

### Containerización
```dockerfile
FROM python:3.10-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Escritura de Tesis

### Estructura Recomendada

1. **Resumen** (1 página)
2. **Introducción** (5-8 páginas)
3. **Estado del Arte** (10-15 páginas)
4. **Metodología** (10-15 páginas)
5. **Experimentación** (10-15 páginas)
6. **Resultados y Discusión** (8-12 páginas)
7. **Conclusiones y Trabajo Futuro** (3-5 páginas)
8. **Referencias**
9. **Apéndices** (código, experimentos adicionales)

### Recursos de Escritura
- [LaTeX Template](https://www.overleaf.com/latex/templates)
- [How to Write a Great Research Paper](https://www.microsoft.com/en-us/research/academic-program/write-great-research-paper/)

---

## Presentación Final

**Duración:** 30 minutos + 10 minutos Q&A

**Contenido:**
1. Motivación y problema (5 min)
2. Estado del arte (5 min)
3. Metodología (8 min)
4. Experimentos y resultados (8 min)
5. Demo en vivo (2 min)
6. Conclusiones (2 min)

---

## Entregable Final

**Fecha límite:** Jueves 21 de mayo, 23:59

**Componentes:**
1. **Tesis completa** (PDF, 50-80 páginas)
2. **Código completo** (GitHub con README detallado)
3. **Modelo deployado** (API funcionando o demo)
4. **Presentación** (slides en PDF)
5. **Video de demo** (opcional, 5 min)

Ver [Requisitos Completos](../proyectos/proyecto-final.md)

---

[← Anterior: Fase 3](fase3-evaluacion.md){: .btn }
