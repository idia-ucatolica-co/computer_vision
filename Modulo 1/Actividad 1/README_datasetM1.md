# Ficha del dataset: conteo y medición de monedas

> Plantilla de la Actividad 1 del Módulo 1. Complete cada sección y conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Qué contiene el dataset y para qué se construyó.

## 2. Autor y fecha
Nombre, código estudiantil y fecha de captura.

## 3. Protocolo de captura
Cámara (modelo y resolución), altura de la cámara en cm, tipo de fondo, iluminación de cada escenario y la dificultad elegida para S3. Registre aquí cualquier cambio frente al protocolo del enunciado.

## 4. Contenido
| Escenario | Fotos | Monedas de 100 | Monedas de 1.000 | Otra denominación | Total de monedas |
|---|---|---|---|---|---|
| S1. Controlado | | | | | |
| S2. Contacto | | | | | |
| S3. Adverso | | | | | |

## 5. Estructura de carpetas
```
VPC_M1_A1_Apellido_Nombre_dataset/
├── README_dataset.md          (esta ficha)
├── data/
│   ├── raw/                   (fotos originales: S1_01.jpg … S3_08.jpg)
│   ├── processed/             (imágenes reducidas, máscaras y tabla de monedas que genera el cuaderno)
│   ├── anotaciones.csv
│   ├── medidas_manuales.csv
│   └── metadatos.csv
```

## 6. Archivos de anotación

**anotaciones.csv**, una fila por foto:

| Columna | Contenido |
|---|---|
| archivo | Nombre de la foto, por ejemplo S1_01.jpg |
| escenario | S1, S2 o S3 |
| n_real | Número de monedas contadas a mano |
| n_100, n_1000 | Monedas de cada denominación. Agregue n_200 o n_500 si usa una tercera |
| valor_real | Valor total en pesos |
| ref_x0, ref_y0, ref_x1, ref_y1 | Rectángulo en píxeles de la foto original que encierra solo la tarjeta de la referencia, con su borde blanco |
| lado_ref_mm | Lado de la referencia medido con regla o calibrador |

**medidas_manuales.csv**, una fila por moneda medida (10 en total, de 3 fotos de S1):

| Columna | Contenido |
|---|---|
| archivo | Foto donde está la moneda |
| x_px, y_px | Centro aproximado de la moneda en la foto original (columna, fila) |
| denominacion | 100, 1000 u otra |
| diametro_mm | Diámetro medido |
| instrumento | regla o calibrador |

**metadatos.csv**, una fila por foto: archivo, dispositivo, resolucion, fecha, altura_cm, iluminacion, fondo.

## 7. Limitaciones y sesgos conocidos
Por ejemplo: una sola cámara, un solo fondo, pocas fotos por escenario o denominaciones ausentes.

## 8. Privacidad
Confirme que ninguna foto del dataset contiene rostros, manos, documentos ni datos personales. La foto de evidencia de autoría va como anexo del informe, no aquí.

## 9. Licencia
Licencia elegida para el dataset y su justificación. Se sugiere CC BY 4.0.
