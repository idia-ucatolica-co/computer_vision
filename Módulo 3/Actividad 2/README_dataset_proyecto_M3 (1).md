# Ficha del dataset del proyecto de inspección visual

> Plantilla de la Actividad 2, versión 3.0, para el Módulo 3. Conserve lo que diligenció en los Módulos 1 y 2 y complete las secciones marcadas como nuevas. Conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Qué producto se inspecciona, para qué se construyó el dataset y en qué módulos se usa.

## 2. Equipo y versión
Integrantes, número de equipo, categoría de MVTec AD, versión de la ficha (3.0) y fecha. Resuma los cambios frente a las versiones de los Módulos 1 y 2.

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
├── labels/              (un archivo .txt por imagen en formato YOLO, vacío si es conforme)
├── guia_anotacion.pdf  
├── revision_anotacion.csv
├── video/               (video de la banda, video_verdad.csv y metadatos_video.csv)
├── sinteticas/          (nuevo: imágenes sintéticas por pliegue, sinteticas.csv y licencia del modelo generativo)
├── aceptacion/          (nuevo: imágenes del lote de aceptación y aceptacion_verdad.csv)
└── bitacora/            (nuevo: bitácora del sistema desplegado)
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

**particion.csv**, una fila por pieza (o por material de origen en texturas): pieza_id, grupo (desarrollo o prueba), pliegue (1 a 5, solo para desarrollo). La prueba es el 20 % de las piezas, se evaluó una sola vez en el Módulo 2 y no se usa en el Módulo 3. El grupo de desarrollo se usa con validación cruzada de 5 pliegues agrupada por pieza en los tres módulos.

**metadatos.csv**, una fila por imagen: archivo, dispositivo, resolucion, calidad_jpeg, fecha, altura_cm, iluminacion.

**labels/**, un archivo por imagen con el mismo nombre y extensión .txt: una línea por caja con `0 x_centro y_centro ancho alto`, normalizados entre 0 y 1. La única clase es 0 = defecto.

**revision_anotacion.csv**, una fila por imagen revisada: archivo, anotador_1, anotador_2, cajas_1, cajas_2, cajas_sin_pareja, iou_medio.

**video/video_verdad.csv**, una fila por pasada: orden, pieza_id, estado (intacta o dañada), grupo (prueba o nueva).

**video/metadatos_video.csv**, una fila por video: archivo, dispositivo, resolucion, fps, duracion_s, altura_cm, iluminacion.

## 7A. Anotación de cajas
Herramienta usada, número de imágenes anotadas y de cajas, tamaño de las cajas en píxeles (mínimo, mediana y máximo), resumen de la guía de anotación, IoU medio entre anotadores, con las cajas emparejadas de mayor a menor IoU y las cajas sin pareja contadas con IoU 0, e imágenes revisadas por tener IoU medio menor que 0,5.

| Grupo | Imágenes defectuosas | Cajas | Cajas por imagen (media) |
|---|---|---|---|
| Desarrollo | | | |
| Variación de iluminación | | | |
| Prueba | | | |

## 7B. Comprobación de atajos
Franja del fondo usada, área bajo la curva ROC obtenida al predecir la clase solo con el fondo y, si superó 0,6, la corrección aplicada y el valor después de corregir.

## 7C. Video de la banda
Cómo se armó la banda, dispositivo, resolución y cuadros por segundo, número de pasadas conformes y defectuosas, piezas usadas (del grupo de prueba o nuevas) y confirmación de que no se usaron piezas de desarrollo.

**sinteticas/sinteticas.csv** (nuevo), una fila por imagen sintética: archivo, pliegue (el pliegue que queda fuera cuando se usa para entrenar, o final si se generó con todo el desarrollo), imagen_base, metodo (gan o difusion), modelo_generativo.

**aceptacion/aceptacion_verdad.csv** (nuevo), una fila por imagen: archivo, pieza_id, estado (intacta o dañada), tipo_defecto.

**bitacora/bitacora.csv** (nuevo), una fila por decisión del sistema desplegado: fecha_hora, archivo, sha256, puntaje, decision, version_modelo, tiempo_ms.

## 7D. Imágenes sintéticas (nuevo)
Camino elegido (red generativa antagónica o difusión de relleno), modelo y licencia, número de sintéticas por pliegue frente a las reales defectuosas, KID frente a las reales y KID de referencia entre dos mitades de las reales, y exactitud de la prueba a ciegas. Confirme que ninguna sintética entró en la validación, en MVTec AD ni en el lote de aceptación.

## 7E. Lote de aceptación (nuevo)
Número de piezas nuevas, cuántas se dañaron y con qué tipos de defecto, imágenes por pieza y por estado, quién registró la verdad y confirmación de que estas piezas no se fotografiaron antes ni se usaron para entrenar o ajustar. Fallos técnicos durante la captura y cómo se corrigieron.

| Grupo | Piezas | Imágenes |
|---|---|---|
| Intactas | | |
| Dañadas | | |
| Total | | |

## 8. Uso de MVTec AD
- test: prueba externa, evaluada una sola vez en el Módulo 2 con su modelo y una sola vez en el Módulo 3 con el sistema elegido y el autoencoder. Las cajas se obtienen de las máscaras de ground_truth, una por componente conexa, y las máscaras evalúan la localización del autoencoder.
- train/good: datos de entrenamiento del autoencoder del Módulo 3.
- Nunca se usa para entrenar modelos supervisados.
- Licencia CC BY-NC-SA 4.0: se cita y no se redistribuye.

## 9. Calidad, limitaciones y sesgos
Imágenes descartadas o marcadas en la tarea C3 del Módulo 1 y por qué. Diferencias conocidas frente a MVTec AD. Otros sesgos, como un solo fondo o pocas piezas de un tipo de defecto.

## 10. Privacidad y licencia
Confirme que las imágenes y el video no tienen rostros, manos ni datos personales. Si usó una herramienta de anotación en línea, indique cuál y que solo se subieron imágenes del dataset propio, no las de MVTec AD. Confirme que la bitácora no guarda datos personales e indique cuánto tiempo se conservan las imágenes y la bitácora. Licencia elegida para el dataset propio (se sugiere CC BY 4.0).
