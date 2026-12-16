# Ficha del dataset del proyecto de inspección visual

> **Para qué sirve:** describe los datos del proyecto (piezas, imágenes, etiquetas, partición, cajas y video). Es la misma ficha del Módulo 1, ahora en la versión 2.0, y se guarda en la carpeta data. No confundir con README_modelo.md, que describe el modelo elegido.
>
> Plantilla de la Actividad 2, versión 2.0, para el Módulo 2. Conserve lo que diligenció en el Módulo 1 y complete las secciones marcadas como nuevas. Conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Qué producto se inspecciona, para qué se construyó el dataset y en qué módulos se usa.

## 2. Equipo y versión
Integrantes, número de equipo, categoría de MVTec AD, versión de la ficha (2.0) y fecha. Resuma los cambios frente a la versión del Módulo 1.

## 3. Estación de captura
Cámara (ESP32-CAM o celular, con la razón si es celular), resolución y calidad JPEG, altura de la cámara, fondo, iluminación y la variación de iluminación usada.

## 4. Piezas y defectos
Número de piezas físicas (en categorías de textura, cada muestra recortada cuenta como una pieza; si varios recortes salen de un mismo material, indique el material de origen, que es la unidad de partición; mínimo 8 materiales), cuántas se dañaron después de fotografiarlas intactas, tipos de defecto provocados y cómo se provocó cada uno.

## 5. Contenido
| Clase / tipo de defecto | Piezas | Imágenes | Desarrollo | Prueba |
|---|---|---|---|---|
| Conforme | | | | |
| Defecto 1: | | | | |
| Defecto 2: | | | | |
| Defecto 3: | | | | |
| Variación de iluminación | | | | |
| Total | | | | |

## 6. Estructura de carpetas
```
data/
├── raw/                  (imágenes originales en JPEG, al menos 640 × 480, nombradas P###_I##.jpg: pieza e imagen)
├── processed/            (salidas de los cuadernos)
├── etiquetas.csv
├── particion.csv        (no cambia frente al Módulo 1)
├── metadatos.csv
├── labels/              (nuevo: un archivo .txt por imagen en formato YOLO, vacío si es conforme)
├── guia_anotacion.pdf   (nuevo)
├── revision_anotacion.csv (nuevo)
└── video/               (nuevo: video de la banda, video_verdad.csv y metadatos_video.csv)
```
MVTec AD no se incluye: cada integrante lo descarga de la página oficial.

## 7. Archivos de anotación

**etiquetas.csv**, una fila por imagen:

| Columna | Contenido |
|---|---|
| archivo | Nombre de la imagen |
| pieza_id | Identificador de la pieza física, por ejemplo P007 |
| origen_id | Solo en categorías de textura: material del que salió el recorte. Vacío en las demás |
| clase | conforme o defectuosa |
| tipo_defecto | Nombre del defecto, vacío si es conforme |
| condicion | normal o variacion_iluminacion. Las de variación se toman solo de piezas de desarrollo y no se usan para entrenar ni ajustar parámetros |
| calidad_ok | 1 si cumple los umbrales de calidad de la tarea C3 del Módulo 1, 0 si no |

**particion.csv**, una fila por pieza (o por material de origen en texturas): pieza_id, grupo (desarrollo o prueba), pliegue (1 a 5, solo para desarrollo). La prueba es el 20 % de las piezas y no se toca hasta la evaluación final del Módulo 2. El grupo de desarrollo se usa con validación cruzada de 5 pliegues agrupada por pieza, en el Módulo 1 y en el Módulo 2.

**metadatos.csv**, una fila por imagen: archivo, dispositivo, resolucion, calidad_jpeg, fecha, altura_cm, iluminacion.

**labels/** (nuevo), un archivo por imagen con el mismo nombre y extensión .txt: una línea por caja con `0 x_centro y_centro ancho alto`, normalizados entre 0 y 1. La única clase es 0 = defecto.

**revision_anotacion.csv** (nuevo), una fila por imagen revisada: archivo, anotador_1, anotador_2, cajas_1, cajas_2, cajas_sin_pareja, iou_medio.

**video/video_verdad.csv** (nuevo), una fila por pasada: orden, pieza_id, estado (intacta o dañada), grupo (prueba o nueva).

**video/metadatos_video.csv** (nuevo), una fila por video: archivo, dispositivo, resolucion, fps, duracion_s, altura_cm, iluminacion.

## 7A. Anotación de cajas (nuevo)
Herramienta usada, número de imágenes anotadas y de cajas, tamaño de las cajas en píxeles (mínimo, mediana y máximo), resumen de la guía de anotación, IoU medio entre anotadores, con las cajas emparejadas de mayor a menor IoU y las cajas sin pareja contadas con IoU 0, e imágenes revisadas por tener IoU medio menor que 0,5.

| Grupo | Imágenes defectuosas | Cajas | Cajas por imagen (media) |
|---|---|---|---|
| Desarrollo | | | |
| Variación de iluminación | | | |
| Prueba | | | |

## 7B. Comprobación de atajos (nuevo)
Franja del fondo usada, área bajo la curva ROC obtenida al predecir la clase solo con el fondo y, si superó 0,6, la corrección aplicada y el valor después de corregir.

## 7C. Video de la banda (nuevo)
Cómo se armó la banda, dispositivo, resolución y cuadros por segundo, número de pasadas conformes y defectuosas, piezas usadas (del grupo de prueba o nuevas) y confirmación de que no se usaron piezas de desarrollo.

## 8. Uso de MVTec AD
- test: prueba externa del Módulo 2, evaluada una sola vez. Las cajas de prueba se obtienen de las máscaras de ground_truth, una por componente conexa.
- train/good: datos del autoencoder del Módulo 3.
- Nunca se usa para entrenar modelos supervisados.
- Licencia CC BY-NC-SA 4.0: se cita y no se redistribuye.

## 9. Calidad, limitaciones y sesgos
Imágenes descartadas o marcadas en la tarea C3 del Módulo 1 y por qué. Diferencias conocidas frente a MVTec AD. Otros sesgos, como un solo fondo o pocas piezas de un tipo de defecto.

## 10. Privacidad y licencia
Confirme que las imágenes y el video no tienen rostros, manos ni datos personales. Si usó una herramienta de anotación en línea, indique cuál y que solo se subieron imágenes del dataset propio, no las de MVTec AD. Licencia elegida para el dataset propio (se sugiere CC BY 4.0).
