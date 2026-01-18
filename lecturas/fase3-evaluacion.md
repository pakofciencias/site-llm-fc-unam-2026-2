---
layout: default
title: "Fase 3: Evaluación"
parent: Lecturas
nav_order: 3
description: "Lecturas de la Fase 3: Evaluación e Interpretabilidad (Semanas 9-12)"
---

# Fase 3: Evaluación e Interpretabilidad
{: .no_toc }

Semanas 9-12
{: .label .label-purple }

Métricas de evaluación, benchmarks, fairness e interpretabilidad de modelos.
{: .fs-6 .fw-300 }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivos de Aprendizaje

- ✅ Implementar métricas de evaluación automática (BLEU, ROUGE, BERTScore)
- ✅ Diseñar evaluaciones humanas rigurosas
- ✅ Analizar sesgos y fairness en LLMs
- ✅ Aplicar técnicas de interpretabilidad
- ✅ Completar evaluación exhaustiva del proyecto

---

## Papers Fundamentales

### Métricas y Benchmarks

**GLUE & SuperGLUE**
- Wang et al. (2019) - [arXiv:1905.00537](https://arxiv.org/abs/1905.00537)
- Benchmarks estándar para NLP

**HELM: Holistic Evaluation of Language Models**
- Liang et al. (2022) - [arXiv:2211.09110](https://arxiv.org/abs/2211.09110)
- Framework completo de evaluación

**BERTScore**
- Zhang et al. (2020) - [arXiv:1904.09675](https://arxiv.org/abs/1904.09675)
- Métrica basada en embeddings

---

### Sesgos y Fairness

**Man is to Computer Programmer as Woman is to Homemaker?**
- Bolukbasi et al. (2016) - [arXiv:1607.06520](https://arxiv.org/abs/1607.06520)
- Sesgos de género en word embeddings

**RealToxicityPrompts**
- Gehman et al. (2020) - [arXiv:2009.11462](https://arxiv.org/abs/2009.11462)
- Evaluación de toxicidad en generación

---

### Interpretabilidad

**In-context Learning and Induction Heads**
- Olsson et al. (2022) - [arXiv:2209.11895](https://arxiv.org/abs/2209.11895)
- Mechanistic interpretability

**Locating and Editing Factual Associations in GPT**
- Meng et al. (2022) - [arXiv:2202.05262](https://arxiv.org/abs/2202.05262)
- Knowledge editing

---

## Evaluación con LLMs

**Judging LLM-as-a-Judge**
- Zheng et al. (2023) - [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)
- Usar GPT-4 para evaluar outputs

---

## Recursos Prácticos

### Librerías de Métricas
```python
from evaluate import load

# BLEU score
bleu = load("bleu")
results = bleu.compute(predictions=preds, references=refs)

# ROUGE score
rouge = load("rouge")
results = rouge.compute(predictions=preds, references=refs)

# BERTScore
bertscore = load("bertscore")
results = bertscore.compute(predictions=preds, references=refs, lang="en")
```

### Benchmarks
- [HELM](https://crfm.stanford.edu/helm/)
- [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)
- [BigBench](https://github.com/google/BIG-bench)

---

## Entregable de Fase 3

**Fecha límite:** Viernes 24 de abril, 23:59

**Contenido:**
1. Evaluación cuantitativa completa (múltiples métricas)
2. Evaluación cualitativa (análisis de casos)
3. Análisis de sesgos y limitaciones
4. Interpretabilidad del modelo
5. Comparación con baselines

Ver [Rúbrica Completa](../proyectos/avances.md)

---

[← Anterior: Fase 2](fase2-finetuning.md){: .btn } [Siguiente: Fase 4 →](fase4-deployment.md){: .btn .btn-primary }
