# Ficha del dataset del proyecto de inspección visual

> Plantilla de la Actividad 2 del Módulo 1. Se actualiza en los Módulos 2 y 3. Conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Qué producto se inspecciona, para qué se construyó el dataset y en qué módulos se usa.

## 2. Equipo y versión
Integrantes, número de equipo, categoría de MVTec AD, versión de la ficha y fecha.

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
├── particion.csv
└── metadatos.csv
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
| calidad_ok | 1 si cumple los umbrales de calidad de la tarea C3, 0 si no |

**particion.csv**, una fila por pieza (o por material de origen en texturas): pieza_id, grupo (desarrollo o prueba), pliegue (1 a 5, solo para desarrollo). La prueba es el 20 % de las piezas y no se toca hasta la evaluación final del Módulo 2. El grupo de desarrollo se usa con validación cruzada de 5 pliegues agrupada por pieza, en el Módulo 1 y en el Módulo 2.

**metadatos.csv**, una fila por imagen: archivo, dispositivo, resolucion, calidad_jpeg, fecha, altura_cm, iluminacion.

## 8. Uso de MVTec AD
- test: prueba externa del Módulo 2.
- train/good: datos del autoencoder del Módulo 3.
- Nunca se usa para entrenar modelos supervisados.
- Licencia CC BY-NC-SA 4.0: se cita y no se redistribuye.

## 9. Calidad, limitaciones y sesgos
Imágenes descartadas o marcadas en la tarea C3 y por qué. Diferencias conocidas frente a MVTec AD. Otros sesgos, como un solo fondo o pocas piezas de un tipo de defecto.

## 10. Privacidad y licencia
Confirme que las imágenes no tienen rostros, manos ni datos personales. Licencia elegida para el dataset propio (se sugiere CC BY 4.0).
