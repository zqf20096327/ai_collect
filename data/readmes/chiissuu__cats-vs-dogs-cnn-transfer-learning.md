# Perros y gatos con CNN y aprendizaje por transferencia

[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green)](LICENSE)
[![Kaggle](https://img.shields.io/badge/Kaggle-notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/chiissuu/cyd-jesus-leon-romero-atienza)

Clasificación de imágenes de perros y gatos con redes neuronales convolucionales en Keras y TensorFlow. Es la práctica de la asignatura de Inteligencia Artificial (curso 2026-2027), presentada a una competición de Kaggle.

Comparo cuatro experimentos, desde una CNN entrenada desde cero hasta VGG16 preentrenada con ImageNet. El modelo elegido obtiene un **98,72 % de accuracy en validación** y un **91,0 % en el Public Score de Kaggle**.

## Contenido

| Archivo | Qué hay |
| --- | --- |
| [`cats-vs-dogs-cnn.ipynb`](cats-vs-dogs-cnn.ipynb) | Notebook ejecutado con el código, las gráficas y la explicación de cada paso |

El notebook sigue este orden:
1. **Configuración:** librerías, semilla 42 e imágenes de 256 × 256 píxeles.
2. **Datos:** 25.000 imágenes de entrenamiento, con un reparto 80/20 entre entrenamiento y validación mediante `image_dataset_from_directory`.
3. **EDA:** recuento por clase para comprobar que perros y gatos están equilibrados.
4. **Experimentos E0–E3:** arquitectura, entrenamiento, curvas de aprendizaje y conclusiones de cada uno.
5. **Comparación y selección** del modelo definitivo.
6. **Evaluación** sobre un conjunto suplementario de 300 imágenes.
7. **Predicciones** para la competición (`submission.csv`).

## Experimentos

| Experimento | Modelo | Accuracy de validación | Pérdida de validación |
| --- | --- | ---: | ---: |
| E0 | CNN de la plantilla, entrenada desde cero (59 M de parámetros) | 69,28 % | 2,0438 |
| E1 | CNN propia con `GlobalAveragePooling2D` (160.322 parámetros) | 70,80 % | 0,5519 |
| **E2** | **VGG16 congelada y clasificador nuevo** | **98,72 %** | **0,0343** |
| E3 | E2 con aumento de datos (volteo horizontal y rotación) | 98,74 % | 0,0346 |

Elegí **E2**: tiene una accuracy prácticamente igual a la de E3, pero menor pérdida y un mejor resultado en el conjunto suplementario.

| Evaluación de E2 | Accuracy |
| --- | ---: |
| Validación | 98,72 % |
| Conjunto suplementario (300 imágenes) | 80,33 % |
| Kaggle · Public Score | 91,0 % |

Las conclusiones principales son tres:
- E0 tiene **sobreajuste**: un 98,56 % en entrenamiento frente a un 69,28 % en validación.
- Reducir los parámetros (E1) mejora un poco la generalización.
- El **aprendizaje por transferencia** (E2) es el salto más grande.

## Ejecutar

Puedes ver el notebook ejecutado o copiarlo y ejecutarlo directamente en [Kaggle](https://www.kaggle.com/code/chiissuu/cyd-jesus-leon-romero-atienza), con **Copy & Edit**.

El notebook está pensado para Kaggle: lee las imágenes de `/kaggle/input/competitions/...`. Para ejecutarlo hace falta unirse a la competición y añadir sus datos al notebook. Las imágenes **no se incluyen** en el repositorio.

En local:

```bash
pip install tensorflow pandas numpy matplotlib jupyter
jupyter notebook cats-vs-dogs-cnn.ipynb
```

Antes, cambia las rutas de `/kaggle/input/...` por la carpeta donde tengas las imágenes. Para entrenar VGG16 en un tiempo razonable hace falta una GPU.

## Tecnologías

Python · TensorFlow · Keras · VGG16 · NumPy · pandas · Matplotlib · Kaggle

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).

## Autor

**Jesús León Romero Atienza**: [github.com/chiissuu](https://github.com/chiissuu)
