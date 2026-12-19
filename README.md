# Clasificación de imágenes de enfermedades de la piel

Comparación de **MLP**, **CNN desde cero**, **ResNet50 preentrenada** y un **Vision Transformer (ViT)** preentrenado en piel para clasificar imágenes en ocho categorías de enfermedades e infecciones cutáneas.

Proyecto del curso de Ciencia de Datos, Universidad de Costa Rica. El artículo completo está en [`docs/articulo_clasificacion_imagenes_piel.pdf`](docs/articulo_clasificacion_imagenes_piel.pdf).

> ⚠️ **Proyecto académico.** No es una herramienta de diagnóstico ni tiene validez clínica: los resultados dependen de un conjunto de datos pequeño recolectado de internet.

## Resultados principales

Conjunto de prueba (233 imágenes). Métrica principal: F1 macro.

| Modelo | F1 macro (prueba) | Tiempo de clasificación |
|---|---|---|
| MLP | 0.506 | 13 s |
| CNN desde cero | 0.641 | 22 s |
| **ResNet50 (transfer learning + ajuste fino)** | **0.958** | **10 s** |
| ViT especializado en piel (extractor + cabeza nueva) | 0.942 | 220 s |

- El aprendizaje por transferencia supera con claridad a las redes entrenadas desde cero con ~700 imágenes de entrenamiento.
- El MLP y la CNN desde cero **sobreajustan** (brecha F1 entrenamiento–validación de 0.30 y 0.26); la aumentación de datos no mejoró su F1 en validación.
- Con Grad-CAM, en los casos revisados las zonas que más aportan a la predicción coinciden con las lesiones. Son solo 4 imágenes: es una exploración inicial.

<p align="center">
  <img src="figures/matriz_confusion_resnet50.png" width="480" alt="Matriz de confusión de ResNet50 en prueba">
  <img src="figures/gradcam_caso1.png" width="560" alt="Grad-CAM sobre un caso de celulitis">
</p>

## Datos

- **Skin Disease Dataset** (Kaggle, `subirbiswas19/skin-disease-dataset`): imágenes de 224×224 en ocho clases (Cellulitis, Impetigo, Athlete Foot, Nail Fungus, Ringworm, Cutaneous Larva, Chickenpox, Shingles).
- Tras eliminar duplicados por hash entre las particiones originales quedaron 1 129 imágenes: **716 entrenamiento / 180 validación / 233 prueba** (validación creada de forma estratificada a partir del entrenamiento original).
- Las imágenes **no se incluyen** en este repositorio; el notebook las descarga con `kagglehub`.

## Metodología

1. Verificación de duplicados con hash criptográfico para evitar fuga de datos entre entrenamiento y prueba.
2. Partición estratificada con semilla fija; análisis exploratorio de clases.
3. Cuatro modelos:
   - **MLP**: imágenes a 64×64, capas densas de 256 y 128 unidades.
   - **CNN desde cero**: 3 bloques convolucionales (32/64/128 filtros 3×3) con max pooling y capa densa de 128.
   - **ResNet50** (ImageNet): primero se entrena una cabeza nueva con la base congelada; luego se descongelan las últimas 15 capas con tasa de aprendizaje 10 veces menor.
   - **ViT** (`tuphamdf/skincare-detection`, Hugging Face): extractor de características con cabeza nueva de 256 neuronas.
4. Adam, lotes de 32, entropía cruzada con pesos de clase, *early stopping* (tope de 40 epochs) y barrido de tasa de aprendizaje {1e-3, 1e-4, 1e-5} elegida por F1 macro en validación. Aumentación (volteo, rotación, zoom) probada en MLP y CNN.
5. Evaluación en prueba y explicación con Grad-CAM.

## Cómo reproducir

Requiere Python 3.12 y GPU (se desarrolló en Google Colab; TensorFlow 2.21.0).

```bash
pip install -r requirements.txt
```

Abre `notebooks/clasificacion_imagenes_piel_mlp_cnn_vit.ipynb` y ejecútalo de principio a fin. El dataset se descarga con `kagglehub` (necesitas tu propia credencial de Kaggle).

> Si GitHub no muestra el notebook por su tamaño, ábrelo con [nbviewer](https://nbviewer.org/).

## Limitaciones

- Conjunto de datos pequeño y desbalanceado, de una sola fuente.
- El ViT se usó como extractor, **sin ajuste fino**, por lo que la comparación con ResNet50 (ajustada) no es del todo pareja.
- Grad-CAM evaluado en solo 4 imágenes.
- No hay evidencia de utilidad clínica sin evaluar imágenes de contextos reales.

## Estructura

```
├── notebooks/   # Código completo con salidas de la corrida final
├── docs/        # Artículo en PDF
├── figures/     # Figuras usadas en este README
├── requirements.txt
└── LICENSE
```

## Contribuciones

Proyecto desarrollado en equipo. Los tres autores participaron en todas las etapas (código, metodología, análisis de resultados y redacción del artículo), y las decisiones de diseño se tomaron en conjunto.

## Autores

Alejandro Bonilla Cortés · Mariana Sánchez Espinoza · Bryan Segura Rivera — Estudiantes de la Universidad de Costa Rica.

## Agradecimientos y referencias

El flujo de trabajo parte de los laboratorios del curso. Referencias completas en el artículo.

## Licencia

Código bajo licencia MIT (ver [`LICENSE`](LICENSE)). Los datos y modelos preentrenados mantienen las licencias de sus autores originales.
