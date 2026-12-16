# Ficha del modelo de inspección visual

> **Para qué sirve:** describe el modelo elegido (arquitectura, entrenamiento, umbral, resultados, costo y limitaciones). Es nueva en este módulo y se guarda en la carpeta docs. No confundir con README_dataset_proyecto.md, que describe los datos y continúa la ficha del Módulo 1.
>
> Plantilla de la Actividad 2 del Módulo 2. Se completa para el modelo elegido en la tarea E1 y se actualiza en el Módulo 3. Guárdela en la carpeta docs.

## 1. Identificación
Nombre del modelo, versión, fecha, equipo y categoría de MVTec AD.

## 2. Uso previsto
Qué decide el modelo, en qué estación y con qué cámara. Usos no previstos, por ejemplo otras categorías de producto, otra iluminación u otro fondo.

## 3. Arquitectura y entrenamiento
| Campo | Valor |
|---|---|
| Tipo de modelo | Red convolucional o detector YOLO |
| Arquitectura y pesos de partida | Por ejemplo, MobileNetV3 preentrenada en ImageNet |
| Licencia de los pesos y de la biblioteca | |
| Resolución de entrada | |
| Aumento de datos | |
| Hiperparámetros elegidos | |
| Número de épocas, igual en los 5 pliegues y en el modelo final | |
| Solo YOLO: val=False, patience y pesos usados (last.pt) | |
| Semilla | |
| Datos de entrenamiento | Grupo de desarrollo completo, versión 2.0 de la ficha del dataset |

## 4. Umbral de decisión
Valor del umbral, cómo se eligió con las predicciones fuera de pliegue según la regla de la tarea E1, meta de sensibilidad por pieza que buscaba y si la alcanzó, y tasa de falsos positivos por pieza que resultó. Si alguna de las dos metas no se cumple, indíquelo como incumplimiento: el umbral no se cambia para cumplirla.

## 5. Resultados
| Conjunto | Sensibilidad por imagen (IC 95 %) | Falsos positivos por imagen (IC 95 %) | Sensibilidad por pieza (IC 95 %) | Falsos positivos por pieza (IC 95 %) | AUC |
|---|---|---|---|---|---|
| Validación cruzada (fuera de pliegue) | | | | | |
| Variación de iluminación | | | | | |
| Grupo de prueba | | | | | |
| MVTec AD test | | | | | |

Si el modelo es un detector, agregue mAP@0,5 y mAP@0,5:0,95 en la validación cruzada y mAP@0,5 en el grupo de prueba y en MVTec AD.

## 6. Costo computacional
| Medida | Valor | Meta del acta o referencia |
|---|---|---|
| Tamaño de los pesos (MB) y número de parámetros | | |
| Memoria pico durante la inferencia | | Meta de memoria del acta |
| Máquina de medición (modelo de CPU o tipo de máquina de Colab) | | |
| Mediana del tiempo de inferencia por imagen en CPU, con al menos 50 imágenes | | |
| Captura + transmisión (Módulo 1, D3) + inferencia, por imagen | | 500 ms por imagen |
| Video: tiempo de procesamiento por cuadro | | 500 ms por imagen |
| Video: tiempo de cómputo por pieza (dato aparte) | | No se compara con los 500 ms |

## 7. Limitaciones y riesgos
Condiciones en las que falla, resultado de la comprobación de atajos, diferencias frente a MVTec AD y tamaño del grupo de prueba.

## 8. Reproducibilidad
Cuaderno y comando con los que se entrena, archivo requirements.txt, ubicación de los pesos en la carpeta models y de las predicciones en la carpeta results.
