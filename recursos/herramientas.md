---
layout: default
title: Herramientas
parent: Recursos
nav_order: 1
---

# Configuración de Herramientas

Guía para configurar tu entorno de desarrollo.

---

## Python

### Instalación

**Versión recomendada:** Python 3.10 o 3.11

**Opciones:**
- [Anaconda](https://www.anaconda.com/download) (recomendado para principiantes)
- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) (ligero)
- [Python.org](https://www.python.org/downloads/) (instalación estándar)

### Entorno Virtual

```bash
# Con conda
conda create -n llms python=3.10
conda activate llms

# Con venv
python -m venv llms_env
source llms_env/bin/activate  # Linux/Mac
# o
llms_env\Scripts\activate  # Windows
```

---

## PyTorch

### Instalación

Visita [pytorch.org](https://pytorch.org/get-started/locally/) para comandos específicos.

```bash
# Con CUDA 12.1 (GPU NVIDIA)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# Sin GPU (CPU only)
pip install torch torchvision torchaudio
```

### Verificación

```python
import torch
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"CUDA version: {torch.version.cuda}")
    print(f"GPU: {torch.cuda.get_device_name(0)}")
```

---

## HuggingFace

### Instalación

```bash
pip install transformers datasets accelerate peft trl
pip install bitsandbytes  # Para quantización
```

### Autenticación

```bash
# Crear token en https://huggingface.co/settings/tokens
huggingface-cli login
```

### Ejemplo de uso

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "gpt2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)

prompt = "Hello, I'm a language model,"
inputs = tokenizer(prompt, return_tensors="pt")
outputs = model.generate(**inputs, max_length=50)
print(tokenizer.decode(outputs[0]))
```

---

## Git y GitHub

### Instalación
- [Git Downloads](https://git-scm.com/downloads)

### Configuración básica

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

### Comandos esenciales

```bash
# Clonar repositorio
git clone https://github.com/usuario/repo.git

# Crear rama
git checkout -b mi-feature

# Agregar cambios
git add .
git commit -m "Descripción del cambio"
git push origin mi-feature

# Actualizar desde main
git pull origin main
```

---

## Jupyter

### Instalación

```bash
pip install jupyter notebook jupyterlab
```

### Uso

```bash
jupyter notebook  # O jupyter lab
```

### Extensiones útiles

```bash
pip install jupyter-contrib-nbextensions
jupyter contrib nbextension install --user
```

---

## Herramientas de Logging

### Weights & Biases

```bash
pip install wandb
wandb login  # Requiere API key de wandb.ai
```

```python
import wandb

wandb.init(project="mi-proyecto-llm")
wandb.config.update({"lr": 1e-4, "batch_size": 8})
wandb.log({"loss": 0.5, "accuracy": 0.9})
```

### MLflow

```bash
pip install mlflow
```

---

## GPU en Colab

### Activar GPU

1. Runtime → Change runtime type
2. Hardware accelerator: GPU (T4)
3. Save

### Verificar

```python
!nvidia-smi
```

### Instalar librerías

```python
!pip install transformers datasets accelerate
```

---

## Troubleshooting

### Out of Memory (OOM)

```python
# Reducir batch size
batch_size = 4  # En lugar de 8 o 16

# Usar gradient accumulation
accumulation_steps = 4  # Simula batch_size * 4

# Usar quantización
from transformers import BitsAndBytesConfig
bnb_config = BitsAndBytesConfig(load_in_8bit=True)
```

### CUDA Not Available

- Verifica drivers: `nvidia-smi`
- Reinstala PyTorch con versión CUDA correcta
- En Colab: reinicia runtime y selecciona GPU

---

## Requirements.txt de Ejemplo

```txt
torch>=2.0.0
transformers>=4.35.0
datasets>=2.14.0
accelerate>=0.24.0
peft>=0.6.0
trl>=0.7.0
bitsandbytes>=0.41.0
wandb>=0.15.0
jupyter>=1.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
```

Instalar todo:
```bash
pip install -r requirements.txt
```
