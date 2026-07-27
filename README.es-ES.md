# Guía de Configuración del Entorno y Entrenamiento

## Instalación y Configuración

1. **Clonar el repositorio**
```bash
git clone https://github.com/1mather/omnid.git
cd lerobot
```

2. **Crear un entorno virtual de Python 3.10 (recomendado: Miniconda)**

```bash
conda create -y -n lerobot python=3.10
conda activate lerobot
```

3. **Instalar ffmpeg si aún no está presente**

```bash
conda install ffmpeg
```

4. **Instalar 🤗 LeRobot**

```bash
pip install --no-binary=av -e .
```

5. **Reinstalar Torch con soporte para CUDA 11.8**

```bash
pip install torch==2.6.0+cu118 torchvision==0.21.0+cu118 --index-url https://download.pytorch.org/whl/cu118
```

6. **Instalar las dependencias de Deformable-DETR**
   Siga las instrucciones en: [https://github.com/fundamentalvision/Deformable-DETR](https://github.com/fundamentalvision/Deformable-DETR)

   > ⚠️ Asegúrese de que la versión de `cudatoolkit` coincida con su versión local de CUDA.

---

## Instrucciones de Entrenamiento

1. **Preparar un archivo de configuración de entrenamiento**
   Use `./config/omnid/training_200k_01234_pretrain.json` como referencia y cree un nuevo archivo de configuración en el directorio correspondiente, por ejemplo: `config/act/training_test.json`.

2. **Editar los parámetros de configuración**

   * `"steps"`: número de pasos de entrenamiento
   * `"type"`: tipo de tarea
   * `"input_features"`: seleccionar las cámaras que se utilizarán para el entrenamiento/evaluación

3. **Iniciar el entrenamiento**
   **Comando general:**

   ```bash
   python3 lerobot/scripts/train.py --config_path=/path/to/config.json
   ```

### Tareas de Ejemplo

**Café (Coffee)**

```bash
python3 lerobot/scripts/train.py \
    --config_path=/root/workspace/OmniD/config/vqbet/get_coffee_random_pos_100/training_200k_01234_pretrain.json
```

**Organizar Mesa de Estudio (Set Study Table)**

```bash
python3 lerobot/scripts/train.py \
    --config_path=/media/jerry/code/OmniD/config/vqbet/get_coffee_random_pos_100/training_200k_01234_pretrain.json
```

### Dataset
https://huggingface.co/datasets/jiaruiguan/omnid_vlabench_dataset_v_0

Puede evaluar sus modelos y crear conjuntos de datos personalizados utilizando vla_evaluation ：https://github.com/1mather/vla_evaluation.git. Este repositorio proporciona seis tareas de referencia (benchmarks) para experimentación.

### Modelos
https://huggingface.co/jiaruiguan/Omnid
