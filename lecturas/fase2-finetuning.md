---
layout: default
title: "Fase 2: Fine-tuning"
parent: Lecturas
nav_order: 2
description: "Lecturas de la Fase 2: Fine-tuning y Experimentación (Semanas 5-8)"
---

# Fase 2: Fine-tuning y Experimentación
{: .no_toc }

Semanas 5-8
{: .label .label-blue }

Técnicas de fine-tuning, prompt engineering y reinforcement learning from human feedback.
{: .fs-6 .fw-300 }

## Tabla de Contenidos
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Objetivos de Aprendizaje

Al finalizar esta fase, deberás ser capaz de:

- ✅ Implementar **fine-tuning completo** y **parameter-efficient fine-tuning** (LoRA, QLoRA)
- ✅ Aplicar técnicas avanzadas de **prompt engineering**
- ✅ Comprender **RLHF** (Reinforcement Learning from Human Feedback)
- ✅ Diseñar experimentos rigurosos con control de variables
- ✅ Tener un **baseline funcional** de tu proyecto

---

## Semana 5: Parameter-Efficient Fine-Tuning

### Paper Fundamental 6: LoRA
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** LoRA: Low-Rank Adaptation of Large Language Models

**Autores:** Hu, Shen, Wallis, Allen-Zhu, Li, Wang, Wang, Chen (2021)

**Venue:** ICLR 2022

**Enlace:** [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)

**¿Por qué es importante?**

LoRA permite fine-tunear LLMs gigantes (GPT-3, LLaMA) con recursos limitados, entrenando solo matrices de bajo rango en lugar de todos los parámetros.

**Conceptos clave:**
- Low-rank decomposition: $W = W_0 + BA$ donde $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$, $r \ll \min(d,k)$
- Freezing pre-trained weights
- Adapter layers vs LoRA
- Rank selection ($r = 4, 8, 16$)

**Preguntas guía:**

1. **Matemáticas:** ¿Por qué la descomposición de bajo rango reduce parámetros? Calcula cuántos parámetros se entrenan con $r=8$ vs full fine-tuning
2. **Implementación:** ¿En qué capas se aplica LoRA? (Query, Key, Value, Output)
3. **Comparación:** LoRA vs Prefix Tuning vs Adapter Layers - ventajas y desventajas
4. **Resultados:** ¿Cómo se compara LoRA con full fine-tuning en términos de performance?
5. **Merging:** ¿Cómo se combinan múltiples adaptadores LoRA?

**Código de referencia:**
```python
from peft import LoraConfig, get_peft_model
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained("mistralai/Mistral-7B-v0.1")

lora_config = LoraConfig(
    r=8,  # Rank
    lora_alpha=32,
    target_modules=["q_proj", "v_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# Output: trainable params: 4M || all params: 7B || trainable%: 0.057%
```

**Material complementario:**
- [PEFT Library](https://github.com/huggingface/peft)
- [LoRA Tutorial](https://huggingface.co/docs/peft/conceptual_guides/lora)

---

### Paper Fundamental 7: QLoRA
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** QLoRA: Efficient Finetuning of Quantized LLMs

**Autores:** Dettmers, Pagnoni, Holtzman, Zettlemoyer (2023)

**Venue:** NeurIPS 2023

**Enlace:** [arXiv:2305.14314](https://arxiv.org/abs/2305.14314)

**¿Por qué es importante?**

QLoRA combina quantización de 4 bits con LoRA, permitiendo fine-tunear modelos de 65B parámetros en una sola GPU de 48GB.

**Conceptos clave:**
- 4-bit NormalFloat (NF4) quantization
- Double quantization
- Paged optimizers
- Compute in bf16, store in int4

**Preguntas guía:**

1. **Quantización:** ¿Qué es NF4 y por qué es mejor que int4 estándar?
2. **Memoria:** Calcula el uso de memoria de un modelo 7B en fp16 vs QLoRA
3. **Performance degradation:** ¿Cuánto performance se pierde con 4-bit?
4. **Guanaco:** ¿Qué modelo entrenaron y cómo se compara con ChatGPT?

**Código de referencia:**
```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    quantization_config=bnb_config,
    device_map="auto"
)
```

---

## Semana 6: Instruction Tuning y Prompt Engineering

### Paper Fundamental 8: Flan
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Finetuned Language Models are Zero-Shot Learners

**Autores:** Wei et al. (2022)

**Venue:** ICLR 2022

**Enlace:** [arXiv:2109.01652](https://arxiv.org/abs/2109.01652)

**¿Por qué es importante?**

Demuestra que fine-tunear en instrucciones diversas mejora dramáticamente el zero-shot performance en tareas no vistas.

**Conceptos clave:**
- Instruction tuning
- Task diversity (60+ datasets)
- Zero-shot generalization
- Templates y prompts

**Preguntas guía:**

1. **Instruction tuning vs prompting:** ¿Cuál es la diferencia?
2. **Diversidad:** ¿Por qué importa entrenar en muchas tareas diferentes?
3. **Emergencia:** ¿A partir de qué tamaño emerge la capacidad de seguir instrucciones?
4. **Datasets:** ¿Qué tipos de tareas se incluyen? (QA, NLI, summarization, etc.)

---

### Paper Fundamental 9: Chain-of-Thought
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

**Autores:** Wei et al. (2022)

**Venue:** NeurIPS 2022

**Enlace:** [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)

**¿Por qué es importante?**

Muestra que pedir al modelo que "piense paso a paso" mejora dramáticamente en tareas de razonamiento matemático y lógico.

**Conceptos clave:**
- Chain-of-thought (CoT) prompting
- Few-shot CoT
- Zero-shot CoT ("Let's think step by step")
- Arithmetic reasoning

**Ejemplo de prompt:**
```
Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls.
Each can has 3 tennis balls. How many tennis balls does he have now?

A: Let's think step by step.
Roger started with 5 balls.
2 cans of 3 tennis balls each is 2 × 3 = 6 tennis balls.
5 + 6 = 11.
The answer is 11.

Q: The cafeteria had 23 apples. If they used 20 to make lunch and bought 6 more,
how many apples do they have?

A: Let's think step by step.
```

**Material complementario:**
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [OpenAI Prompt Engineering](https://platform.openai.com/docs/guides/prompt-engineering)

---

## Semana 7: Reinforcement Learning from Human Feedback

### Paper Fundamental 10: InstructGPT
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Training language models to follow instructions with human feedback

**Autores:** Ouyang et al. (2022)

**Venue:** NeurIPS 2022

**Enlace:** [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)

**¿Por qué es importante?**

Base de ChatGPT. Introduce el pipeline completo de RLHF para alinear LLMs con preferencias humanas.

**Conceptos clave:**
- RLHF pipeline: SFT → Reward Model → PPO
- Human labelers y preferencias
- Alignment vs capabilities
- Helpfulness, Honesty, Harmlessness (HHH)

**Pipeline de RLHF:**

1. **Supervised Fine-Tuning (SFT):** Entrenar en demostraciones de alta calidad
2. **Reward Model (RM):** Entrenar modelo que predice preferencias humanas
3. **Reinforcement Learning (PPO):** Optimizar policy para maximizar reward

**Preguntas guía:**

1. **SFT vs RLHF:** ¿Por qué no es suficiente con SFT?
2. **Reward Model:** ¿Cómo se entrena? ¿Qué arquitectura usa?
3. **PPO:** ¿Qué es Proximal Policy Optimization? ¿Por qué se usa?
4. **Alignment tax:** ¿Se pierde capacidad en benchmarks al alinear?
5. **Overoptimization:** ¿Qué pasa si se entrena demasiado con RL?

---

### Lectura Complementaria: PPO
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Título:** Proximal Policy Optimization Algorithms

**Autores:** Schulman, Wolski, Dhariwal, Radford, Klimov (2017)

**Enlace:** [arXiv:1707.06347](https://arxiv.org/abs/1707.06347)

**Relevancia:** Algoritmo de RL usado en InstructGPT y ChatGPT.

---

### Paper Fundamental 11: DPO
{: .d-inline-block }

OBLIGATORIO
{: .label .label-red }

**Título:** Direct Preference Optimization: Your Language Model is Secretly a Reward Model

**Autores:** Rafailov, Sharma, Mitchell, Ermon, Manning, Finn (2023)

**Venue:** NeurIPS 2023

**Enlace:** [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)

**¿Por qué es importante?**

DPO elimina la necesidad de entrenar un reward model separado y usar PPO, simplificando RLHF dramáticamente.

**Conceptos clave:**
- Direct preference optimization
- Bradley-Terry model
- Implicit reward modeling
- Stability vs PPO

**Ecuación DPO:**
$$\mathcal{L}_{\text{DPO}}(\pi_\theta; \pi_{\text{ref}}) = -\mathbb{E}_{(x,y_w,y_l) \sim \mathcal{D}} \left[ \log \sigma \left( \beta \log \frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)} \right) \right]$$

**Preguntas guía:**

1. **Simplificación:** ¿Cómo elimina DPO la necesidad de un reward model?
2. **Comparación:** DPO vs RLHF - ventajas y desventajas
3. **Implementación:** ¿Es más fácil implementar DPO que PPO?
4. **Performance:** ¿Cómo se comparan los resultados?

**Código de referencia:**
```python
from trl import DPOTrainer

dpo_trainer = DPOTrainer(
    model,
    ref_model,
    args=training_args,
    beta=0.1,  # Temperature parameter
    train_dataset=dataset,
    tokenizer=tokenizer,
)

dpo_trainer.train()
```

---

## Semana 8: Experimentación y Baseline

### Actividades Prácticas

Esta semana está dedicada a implementar el baseline de tu proyecto:

1. **Selección de dataset** y preparación de datos
2. **Implementación de baseline** (modelo pre-entrenado sin fine-tuning)
3. **Fine-tuning con LoRA/QLoRA**
4. **Logging de experimentos** (Weights & Biases, MLflow)
5. **Análisis preliminar de resultados**

### Recursos Técnicos

**Datasets populares:**
- [HuggingFace Datasets](https://huggingface.co/datasets)
- [EleutherAI Datasets](https://www.eleuther.ai/)
- [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca)
- [LIMA](https://huggingface.co/datasets/GAIR/lima)

**Frameworks:**
- [HuggingFace Transformers](https://github.com/huggingface/transformers)
- [PEFT](https://github.com/huggingface/peft)
- [TRL (Transformer Reinforcement Learning)](https://github.com/huggingface/trl)
- [Axolotl](https://github.com/OpenAccess-AI-Collective/axolotl)

**Logging:**
- [Weights & Biases](https://wandb.ai/)
- [MLflow](https://mlflow.org/)
- [TensorBoard](https://www.tensorflow.org/tensorboard)

---

## Lecturas Complementarias

### Constitutional AI
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Título:** Constitutional AI: Harmlessness from AI Feedback

**Autores:** Bai et al. (2022)

**Enlace:** [arXiv:2212.08073](https://arxiv.org/abs/2212.08073)

**Relevancia:** Alternativa a RLHF usando AI feedback en lugar de humanos.

---

### RLAIF
{: .d-inline-block }

RECOMENDADO
{: .label .label-yellow }

**Título:** RLAIF: Scaling Reinforcement Learning from Human Feedback with AI Feedback

**Autores:** Lee et al. (2023)

**Enlace:** [arXiv:2309.00267](https://arxiv.org/abs/2309.00267)

**Relevancia:** Usar LLMs como judges para generar preferencias.

---

## Entregable de Fase 2

**Fecha límite:** Viernes 21 de marzo, 23:59

**Formato:**
- Documento PDF (10-15 páginas)
- Repositorio de GitHub con código
- Logs de experimentos (W&B/MLflow)

**Contenido requerido:**

1. **Descripción del dataset** (2-3 páginas)
   - Estadísticas descriptivas
   - Análisis exploratorio
   - Splits (train/val/test)

2. **Baseline implementation** (2-3 páginas)
   - Modelo base seleccionado
   - Hiperparámetros
   - Resultados sin fine-tuning

3. **Fine-tuning experiments** (3-5 páginas)
   - Configuración de LoRA/QLoRA
   - Diferentes configuraciones probadas
   - Curvas de entrenamiento (loss, learning rate)

4. **Resultados preliminares** (2-3 páginas)
   - Métricas cuantitativas
   - Ejemplos cualitativos
   - Análisis de errores

5. **Próximos pasos** (1 página)

Ver [Rúbrica Completa](../proyectos/avances.md)

---

[← Anterior: Fase 1](fase1-fundamentos.md){: .btn } [Siguiente: Fase 3 →](fase3-evaluacion.md){: .btn .btn-primary }
