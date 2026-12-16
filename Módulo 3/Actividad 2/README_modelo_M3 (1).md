# Ficha del modelo de inspección visual

> Plantilla de la Actividad 2, versión 2.0, para el Módulo 3. Se completa para el sistema elegido en la tarea D1 del Módulo 3. Conserve como anexo la versión del Módulo 2. Guárdela en la carpeta docs.

## 1. Identificación
Nombre del modelo, versión, fecha, equipo y categoría de MVTec AD.

## 2. Uso previsto
Qué decide el modelo, en qué estación y con qué cámara. Usos no previstos, por ejemplo otras categorías de producto, otra iluminación u otro fondo.

## 3. Arquitectura y entrenamiento
| Campo | Valor |
|---|---|
| Tipo de modelo | Red convolucional, detector YOLO, autoencoder o autoencoder variacional |
| Arquitectura y pesos de partida | Por ejemplo, MobileNetV3 preentrenada en ImageNet |
| Licencia de los pesos y de la biblioteca | |
| Resolución de entrada | |
| Aumento de datos | |
| Hiperparámetros elegidos | |
| Número de épocas, igual en los 5 pliegues y en el modelo final | |
| Solo YOLO: val=False, patience y pesos usados (last.pt) | |
| Solo autoencoder: tamaño del espacio latente, pérdida y suavizado del mapa de anomalía | |
| Imágenes sintéticas usadas en el entrenamiento: método y cantidad | |
| Semilla | |
| Datos de entrenamiento | Grupo de desarrollo completo, versión 3.0 de la ficha del dataset, más train/good de MVTec AD si es el autoencoder |

## 4. Umbral de decisión
Valor del umbral, cómo se eligió con las predicciones fuera de pliegue según la regla de la tarea E1 del Módulo 2, meta de sensibilidad por pieza que buscaba y si la alcanzó, y tasa de falsos positivos por pieza que resultó. Si alguna de las dos metas no se cumple, indíquelo como incumplimiento: el umbral no se cambia para cumplirla.

## 5. Resultados
| Conjunto | Sensibilidad por imagen (IC 95 %) | Falsos positivos por imagen (IC 95 %) | Sensibilidad por pieza (IC 95 %) | Falsos positivos por pieza (IC 95 %) | AUC |
|---|---|---|---|---|---|
| Validación cruzada (fuera de pliegue) | | | | | |
| Variación de iluminación | | | | | |
| MVTec AD test | | | | | |
| Lote de aceptación | | | | | |

Si el modelo es un detector, agregue mAP@0,5 y mAP@0,5:0,95 en la validación cruzada y mAP@0,5 en MVTec AD. Si es el autoencoder, agregue el área bajo la curva ROC por píxel en MVTec AD.

## 6. Costo computacional
| Medida | Valor | Meta del acta o referencia |
|---|---|---|
| Tamaño de los pesos (MB) y número de parámetros | | |
| Memoria pico durante la inferencia | | Meta de memoria del acta |
| Máquina de medición (modelo de CPU o tipo de máquina de Colab) | | |
| Mediana del tiempo de inferencia por imagen en CPU, con al menos 50 imágenes | | |
| Captura + transmisión (Módulo 1, D3) + inferencia, por imagen | | 500 ms por imagen |
| Sistema desplegado: mediana del tiempo desde la captura hasta la decisión, con al menos 50 capturas | | 500 ms por imagen |

## 7. Limitaciones y riesgos
Condiciones en las que falla, resultado de la comprobación de atajos, efecto de las imágenes sintéticas, diferencias frente a MVTec AD y tamaño del lote de aceptación.

## 7A. Despliegue (nuevo)
Máquina, red y forma de captura, archivo de la bitácora, tiempo de conservación de imágenes y bitácora, y cambios necesarios para instalarlo en la planta.

## 7B. Aceptación (nuevo)
Resultado de cada criterio de éxito frente a su meta, con su intervalo, y la recomendación del acta de aceptación: aceptar, aceptar con condiciones o rechazar.

## 8. Reproducibilidad
Cuaderno y comando con los que se entrena, archivo requirements.txt, ubicación de los pesos en la carpeta models y de las predicciones en la carpeta results.
