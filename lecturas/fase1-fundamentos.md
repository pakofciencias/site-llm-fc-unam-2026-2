---
layout: default
title: "Fase 1: Fundamentos"
parent: Lecturas
nav_order: 1
description: "Lecturas de la Fase 1: Fundamentos y Estado del Arte (Semanas 1-4)"
---

# Fase 1: Fundamentos y Estado del Arte
{: .no_toc }

Semanas 1-4
{: .label .label-green }

Arquitectura de transformers, mecanismos de atención y papers fundamentales del campo.
{: .fs-6 .fw-300 }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivos de Aprendizaje

Al finalizar esta fase, deberás ser capaz de:

- ✅ Explicar matemáticamente el mecanismo de **self-attention** y **multi-head attention**
- ✅ Comprender la arquitectura completa de los **Transformers**
- ✅ Distinguir entre modelos **encoder-only**, **decoder-only** y **encoder-decoder**
- ✅ Entender el proceso de **tokenización** (BPE, WordPiece, SentencePiece)
- ✅ Analizar **scaling laws** y fenómenos emergentes en LLMs
- ✅ Tener una propuesta de proyecto bien fundamentada con revisión de literatura

---

## Semana 1: Introducción a Transformers

### Paper Fundamental 1: Attention is All You Need
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Autores:** Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin (2017)

**Venue:** NeurIPS 2017

**Enlace:** [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)

**¿Por qué es importante?**

Este paper introduce la arquitectura Transformer que revolucionó el NLP y es la base de todos los LLMs modernos (BERT, GPT, T5, etc.). Elimina las recurrencias (RNNs/LSTMs) y se basa completamente en mecanismos de atención.

**Conceptos clave:**
- Self-attention y scaled dot-product attention
- Multi-head attention
- Positional encodings
- Layer normalization y residual connections
- Encoder-decoder architecture

**Preguntas guía para la lectura:**

1. **Matemáticas:** ¿Cómo se calcula la atención? Reproduce la ecuación $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$
2. **Arquitectura:** ¿Por qué se usan múltiples cabezas de atención en lugar de una sola?
3. **Positional Encodings:** ¿Por qué son necesarios? ¿Cómo se calculan las encodings sinusoidales?
4. **Complejidad:** ¿Cuál es la complejidad computacional de self-attention vs RNNs?
5. **Resultados:** ¿En qué tareas se evaluó el modelo? ¿Qué métricas se usaron?

**Material complementario:**
- [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/) - Visualización excelente
- [Attention? Attention!](https://lilianweng.github.io/posts/2018-06-24-attention/) - Blog post detallado
- [Código oficial en TensorFlow](https://github.com/tensorflow/tensor2tensor)

---

### Lectura Complementaria: Neural Machine Translation by Jointly Learning to Align and Translate
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Autores:** Bahdanau, Cho, Bengio (2015)

**Enlace:** [arXiv:1409.0473](https://arxiv.org/abs/1409.0473)

**Relevancia:** Introduce el mecanismo de atención original (pre-Transformer) que inspiró los desarrollos posteriores.

---

## Semana 2: BERT y GPT

### Paper Fundamental 2: BERT
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding

**Autores:** Devlin, Chang, Lee, Toutanova (2019)

**Venue:** NAACL 2019

**Enlace:** [arXiv:1810.04805](https://arxiv.org/abs/1810.04805)

**¿Por qué es importante?**

BERT popularizó el paradigma "pre-train, then fine-tune" y demostró el poder del pre-entrenamiento bidireccional con Masked Language Modeling (MLM).

**Conceptos clave:**
- Masked Language Modeling (MLM)
- Next Sentence Prediction (NSP)
- Encoder-only architecture
- Transfer learning para NLP
- WordPiece tokenization

**Preguntas guía:**

1. **Pre-entrenamiento:** ¿En qué consiste MLM? ¿Qué porcentaje de tokens se enmascaran?
2. **Bidireccionalidad:** ¿Por qué BERT es bidireccional y GPT es unidireccional?
3. **Fine-tuning:** ¿Cómo se adapta BERT a tareas downstream (clasificación, QA, NER)?
4. **Comparación:** ¿Qué ventajas tiene BERT sobre embeddings previos (Word2Vec, GloVe)?
5. **Limitaciones:** ¿Qué no puede hacer BERT bien?

**Material complementario:**
- [The Illustrated BERT](http://jalammar.github.io/illustrated-bert/)
- [HuggingFace BERT](https://huggingface.co/docs/transformers/model_doc/bert)

---

### Paper Fundamental 3: GPT-2
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Language Models are Unsupervised Multitask Learners

**Autores:** Radford, Wu, Child, Luan, Amodei, Sutskever (2019)

**Enlace:** [OpenAI Blog](https://openai.com/research/better-language-models) | [Paper PDF](https://d4mucfpksywv.cloudfront.net/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)

**¿Por qué es importante?**

GPT-2 demostró que los modelos de lenguaje autoregresivos pueden realizar múltiples tareas sin fine-tuning explícito, solo con prompts adecuados (zero-shot learning).

**Conceptos clave:**
- Decoder-only architecture
- Autoregressive language modeling
- Zero-shot task transfer
- BPE tokenization
- Dataset WebText

**Preguntas guía:**

1. **Objetivo de entrenamiento:** ¿Cómo difiere el objetivo de GPT de BERT?
2. **Zero-shot:** ¿Qué significa zero-shot learning? Da ejemplos del paper
3. **Escalabilidad:** ¿Cómo varían los resultados con el tamaño del modelo?
4. **Generación:** ¿Qué técnicas de decodificación se mencionan (greedy, beam search, sampling)?
5. **Controversia:** ¿Por qué OpenAI no liberó el modelo completo inicialmente?

**Material complementario:**
- [The Illustrated GPT-2](http://jalammar.github.io/illustrated-gpt2/)
- [GPT-2 en HuggingFace](https://huggingface.co/gpt2)

---

### Lectura Complementaria: Tokenización
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Paper:** Neural Machine Translation of Rare Words with Subword Units

**Autores:** Sennrich, Haddow, Birch (2016)

**Enlace:** [arXiv:1508.07909](https://arxiv.org/abs/1508.07909)

**Relevancia:** Introduce Byte-Pair Encoding (BPE), algoritmo de tokenización usado en GPT.

**Recursos adicionales:**
- [HuggingFace Tokenizers](https://huggingface.co/docs/tokenizers/index)
- [SentencePiece](https://github.com/google/sentencepiece)

---

## Semana 3: Scaling y Emergent Abilities

### Paper Fundamental 4: GPT-3
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Language Models are Few-Shot Learners

**Autores:** Brown et al. (2020)

**Venue:** NeurIPS 2020

**Enlace:** [arXiv:2005.14165](https://arxiv.org/abs/2005.14165)

**¿Por qué es importante?**

GPT-3 (175B parámetros) demostró que escalar modelos produce habilidades emergentes como few-shot learning, arithmetic reasoning y código.

**Conceptos clave:**
- In-context learning
- Few-shot prompting
- Scaling laws
- Emergent abilities
- Dataset Common Crawl

**Preguntas guía:**

1. **In-context learning:** ¿Qué es y cómo difiere de fine-tuning?
2. **Few-shot vs Zero-shot:** ¿Cómo afecta el número de ejemplos en el prompt?
3. **Tareas emergentes:** ¿Qué tareas puede hacer GPT-3 que GPT-2 no podía?
4. **Limitaciones:** ¿En qué tareas falla GPT-3? ¿Por qué?
5. **Costos:** ¿Cuál es el costo estimado de entrenar GPT-3?

---

### Paper Fundamental 5: Scaling Laws
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Scaling Laws for Neural Language Models

**Autores:** Kaplan et al. (2020)

**Venue:** arXiv

**Enlace:** [arXiv:2001.08361](https://arxiv.org/abs/2001.08361)

**¿Por qué es importante?**

Establece leyes de potencia que predicen el desempeño de LLMs en función de parámetros, datos y cómputo. Fundamental para decisiones de entrenamiento.

**Conceptos clave:**
- Power laws: $L(N) \propto N^{-\alpha}$
- Compute-optimal training
- Chinchilla scaling
- Data requirements vs model size

**Preguntas guía:**

1. **Leyes de potencia:** ¿Qué variables escalan con leyes de potencia?
2. **Compute budget:** Dado un presupuesto fijo, ¿es mejor más datos o más parámetros?
3. **Overfitting:** ¿Cuándo ocurre? ¿Cómo evitarlo?
4. **Predicciones:** ¿Se pueden predecir los resultados de GPT-4?

---

### Lectura Complementaria: Emergent Abilities
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Título:** Emergent Abilities of Large Language Models

**Autores:** Wei et al. (2022)

**Enlace:** [arXiv:2206.07682](https://arxiv.org/abs/2206.07682)

**Relevancia:** Catálogo de habilidades que emergen solo en modelos grandes (>100B parámetros).

---

### Lectura Complementaria: Modelos Open-Source
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**LLaMA: Open and Efficient Foundation Language Models**

**Autores:** Touvron et al. (2023)

**Enlace:** [arXiv:2302.13971](https://arxiv.org/abs/2302.13971)

**Relevancia:** Modelos open-source de alta calidad (7B-65B params). Base de muchos modelos actuales.

**Mistral 7B**

**Enlace:** [arXiv:2310.06825](https://arxiv.org/abs/2310.06825)

**Relevancia:** Modelo de 7B que rivaliza con modelos de 13B+ gracias a técnicas de entrenamiento avanzadas.

---

## Semana 4: Preparación de Propuesta de Proyecto

### Actividades

Esta semana está dedicada a:

1. **Revisión de literatura** para tu proyecto
2. **Definición del problema** y objetivos
3. **Identificación de datasets** y recursos necesarios
4. **Escritura de la propuesta** (ver [Guía de Propuesta](../proyectos/propuesta.md))

### Lecturas Sugeridas

Dependen de tu área de proyecto. Ejemplos:

**Si trabajas en fine-tuning:**
- Papers de LoRA, QLoRA (Fase 2)

**Si trabajas en evaluación:**
- Papers de benchmarks (Fase 3)

**Si trabajas en multimodal:**
- CLIP, BLIP, LLaVA

**Si trabajas en retrieval:**
- RAG, Dense Passage Retrieval

{: .note }
> **Consulta con el profesor** para identificar lecturas relevantes a tu proyecto específico.

---

## Recursos Adicionales

### Libros
- [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) - Jurafsky & Martin (Cap. 10-11)
- [Dive into Deep Learning](https://d2l.ai/) - Zhang et al. (Cap. 10-11)

### Cursos
- [Stanford CS224N](http://web.stanford.edu/class/cs224n/) - Natural Language Processing with Deep Learning
- [Hugging Face Course](https://huggingface.co/course/chapter1/1) - Transformers

### Videos
- [Andrej Karpathy - GPT from Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [3Blue1Brown - Attention in Transformers](https://www.youtube.com/watch?v=eMlx5fFNoYc)

---

## Entregable de Fase 1

**Fecha límite:** Viernes 21 de febrero, 23:59

**Formato:** Documento PDF (5-10 páginas)

**Contenido requerido:**

1. **Título y resumen del proyecto** (1 página)
2. **Introducción y motivación** (1-2 páginas)
3. **Revisión de literatura** (2-3 páginas)
   - Mínimo 5 papers relacionados
   - Análisis crítico de trabajos previos
4. **Metodología propuesta** (1-2 páginas)
   - Descripción técnica del enfoque
   - Datasets a utilizar
   - Arquitectura/modelo base
5. **Plan de trabajo** (1 página)
   - Timeline de las próximas 3 fases
   - Recursos necesarios
6. **Referencias bibliográficas**

Ver [Rúbrica Completa](../proyectos/propuesta.md)

---

[Siguiente: Fase 2 - Fine-tuning →](fase2-finetuning.md){: .btn .btn-primary }
