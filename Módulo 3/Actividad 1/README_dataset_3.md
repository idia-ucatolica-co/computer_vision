# Ficha del dataset: radiografías de tórax pediátricas

> Plantilla de la Actividad 1 del Módulo 3. Complete cada sección y conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Para qué se construyó el dataset, qué clases tiene y qué preguntas del hospital responde.

## 2. Autor y versión
Nombre, código estudiantil, versión de la ficha y fecha.

## 3. Origen y licencia
Fuente: Kermany, D., Zhang, K. y Goldbaum, M. (2018). *Labeled Optical Coherence Tomography (OCT) and Chest X-Ray Images for Classification*, Mendeley Data, versión 2, archivo ChestXRay2017.zip. Licencia CC BY 4.0: se puede usar y redistribuir citando la fuente. Fecha de descarga y tamaño del archivo.

## 4. Etiquetas y pacientes
- Regla con la que obtuvo la clase de cada imagen (normal, bacteriana o viral) y, si trabajó con dos clases, por qué.
- Regla con la que obtuvo el identificador del paciente, con tres ejemplos de nombres de archivo y el identificador que resulta.
- Identificadores compartidos entre carpetas y cómo los trató.
- Duplicados encontrados con SHA-256 y cuáles eliminó.

## 5. Partición por paciente
| Clase | Pacientes en entrenamiento | Imágenes en entrenamiento | Pacientes en validación | Imágenes en validación | Pacientes en prueba | Imágenes en prueba |
|---|---|---|---|---|---|---|
| Normal | | | | | | |
| Bacteriana | | | | | | |
| Viral | | | | | | |
| Total | | | | | | |

Regla para la clase de un paciente con imágenes de dos clases. Confirmación, por código, de que ningún paciente aparece en dos grupos.

## 6. Selección para el ajuste fino
Número de imágenes por clase de entrenamiento y de validación usadas en el ajuste fino y en la sonda lineal, de cuántos pacientes salen y con qué semilla se fijaron. Si usó una muestra del grupo de prueba, su tamaño y cuándo se fijó.

## 7. Archivos
```
VPC_M3_A1_Apellido_Nombre_dataset/
├── README_dataset.md      (esta ficha)
├── inventario.csv         (archivo, carpeta_origen, clase, paciente_id, sha256, duplicado)
├── particion.csv          (paciente_id, clase_paciente, grupo = entrenamiento, validacion o prueba)
└── seleccion.csv          (archivo, grupo, usado_en_ajuste = 1 o 0)
```
Las imágenes no se incluyen en el ZIP: el cuaderno las lee del archivo original descargado de Mendeley Data. Tampoco se incluye el adaptador LoRA, porque es un derivado de MedGemma y su distribución está sujeta a los términos de HAI-DEF.

## 8. Calidad, limitaciones y sesgos
Desbalance entre clases, origen de un solo centro, rango de edad, textos o marcas en las imágenes, calidad de las etiquetas y cualquier otra limitación que encontró.

## 9. Privacidad y uso
Las imágenes son públicas y anonimizadas. Indique que no intentó reidentificar a ningún paciente, que el trabajo es académico y que los resultados no son un diagnóstico.
