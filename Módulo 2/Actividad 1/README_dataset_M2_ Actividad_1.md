# Ficha del dataset: uso del suelo con Sentinel-2

> Plantilla de la Actividad 1 del Módulo 2. Complete cada sección y conserve los nombres de archivos y columnas.

## 1. Descripción y propósito
Qué contiene el dataset y para qué se construyó.

## 2. Autor y fecha
Nombre, código estudiantil y fecha.

## 3. Zona de estudio
Municipio y departamento, coordenadas de las esquinas del rectángulo de 10 × 10 km (longitud y latitud, EPSG:4326), tesela de Sentinel-2 que la contiene y sistema UTM de esa tesela, que es el sistema de trabajo.

## 4. Escenas
Fuente: Earth Search, colección sentinel-2-c1-l2a. Las escenas no se entregan: se identifican aquí y el cuaderno debe descargarlas a partir de escenas.csv.

**Cómo obtener los identificadores.** Earth Search es un catálogo STAC que se consulta desde el código. Su dirección no es una página web: si la abre en el navegador solo verá texto JSON, y eso es normal. Use esta dirección dentro del cuaderno:

```
https://earth-search.aws.element84.com/v1
```

Ejemplo mínimo (reemplace `bbox`, las fechas y la tesela por los de su zona; el paso a paso completo está en el enunciado, sección «Cómo descargar las escenas de Earth Search»):

```python
!pip install -q pystac-client rasterio
from pystac_client import Client
import pandas as pd

catalogo = Client.open("https://earth-search.aws.element84.com/v1")
bbox = [-74.95, 4.10, -74.86, 4.19]  # lon/lat mín y máx (EPSG:4326)
busqueda = catalogo.search(
    collections=["sentinel-2-c1-l2a"],
    bbox=bbox,
    datetime="2024-01-01/2024-12-31",
    query={"eo:cloud_cover": {"lt": 40}},  # filtro inicial
)
items = list(busqueda.items())
print(len(items), "escenas encontradas")

filas = [{"fecha": it.datetime.date().isoformat(),
          "id_escena": it.id,
          "tesela": it.properties["grid:code"]} for it in items]
escenas = pd.DataFrame(filas).sort_values("fecha")
print(escenas["tesela"].value_counts())

escenas = escenas[escenas["tesela"] == "MGRS-18NWK"].copy()   # su tesela
escenas["principal"] = 0
escenas["serie"] = 0
escenas["pct_valido_zona"] = None
escenas["pct_valido_cultivo"] = None
columnas = ["principal", "serie", "fecha", "id_escena", "tesela",
            "pct_valido_zona", "pct_valido_cultivo"]
escenas[columnas].to_csv("escenas.csv", index=False)
```

Para leer una banda recortada a la zona, con `rasterio` y la escala y el desplazamiento de la reflectancia de los metadatos, siga el paso 4 del enunciado.

| Principal | Serie | Fecha | Identificador de la escena | Tesela | % válido en la zona | % válido en polígonos del cultivo |
|---|---|---|---|---|---|---|
| 1 | 0 o 1 | | | | | |
| 0 | 1 | | | | | |
| … | | | | | | |

Una escena puede ser principal y de la serie a la vez: en ese caso lleva 1 en ambas columnas.

Criterios: la escena principal tiene al menos 90 % de píxeles válidos en la zona, y la serie tiene al menos 6 fechas del mismo año con al menos 80 % de píxeles válidos en los polígonos del cultivo. Son no válidos los valores 0, 1, 3, 8, 9 y 10 de la banda SCL, llevada a 10 m con vecino más cercano. Reporte el porcentaje de píxeles válidos en los polígonos de agua y de construido o suelo desnudo, y si encontró falsos positivos de SCL en esas clases.

Indique también las bandas usadas, el método para llevar las de 20 m a 10 m y la escala y el desplazamiento de reflectancia aplicados.

## 5. Etiquetas
| Clase | Polígonos en entrenamiento | Bloques de entrenamiento | Polígonos en prueba | Bloques de prueba | Píxeles en entrenamiento (antes y después del máximo de 2.000) | Píxeles en prueba |
|---|---|---|---|---|---|---|
| cultivo | | | | | | |
| pasto | | | | | | |
| bosque | | | | | | |
| agua | | | | | | |
| construido | | | | | | |

Mínimos: 10 polígonos por clase, de al menos 0,5 ha y a 20 m del borde, con presencia en al menos 5 bloques de entrenamiento y 2 de prueba.

Indique la herramienta de digitalización, los criterios para asignar cada clase y el cultivo elegido para la serie temporal, con sus polígonos y la fuente con la que lo identificó: Corine a nivel de cultivos transitorios o permanentes, imágenes de alta resolución o conocimiento local. No incluya nombres de propietarios ni de predios.

**Comparación con Corine Land Cover.** Versión del mapa del IDEAM usada (escala 1:100.000, periodo 2020), tabla de correspondencia entre las clases de Corine y las cinco de esta actividad, porcentaje de polígonos que coinciden y explicación de las diferencias, incluidas las que vienen de la unidad mínima de mapeo y del desfase entre el año del mapa y el de la escena.

## 6. Partición
Número de bloques de entrenamiento y de prueba, reparto de los bloques de entrenamiento en 5 pliegues y clases presentes en cada pliegue. Incluya la figura de la cuadrícula con los polígonos coloreados por grupo y por pliegue, e indique si reasignó bloques o agregó polígonos y por qué.

## 7. Archivos
```
VPC_M2_A1_Apellido_Nombre_dataset/
├── README_dataset.md        (esta ficha)
└── data/
    ├── processed/           (cubo de datos recortado a la zona, índices, máscaras y mapa final)
    ├── etiquetas.geojson    (propiedades: poligono_id, clase, clase_corine, cultivo_serie = 1 si se usa en la Parte F)
    ├── bloques.geojson      (propiedades: bloque_id, grupo = entrenamiento o prueba, pliegue = 1 a 5 solo en entrenamiento)
    └── escenas.csv          (columnas: principal, serie, fecha, id_escena, tesela, pct_valido_zona, pct_valido_cultivo; principal y serie valen 0 o 1)
```
Las escenas originales no se incluyen en el ZIP porque pesan demasiado: el cuaderno las descarga de nuevo con los identificadores de escenas.csv.

## 8. Limitaciones y sesgos conocidos
Incluya siempre que las etiquetas se dibujaron sobre la misma imagen que se clasifica, sin verificación en campo. Otros ejemplos: clases con pocos polígonos, pliegues sin alguna clase, confusión entre cultivo y pasto o fechas perdidas por nubes.

## 9. Licencia y atribución
Las imágenes Sentinel-2 son de uso libre con atribución: «Contiene datos modificados de Copernicus Sentinel [año]». Cite también el mapa de coberturas del IDEAM, periodo 2020. Indique la licencia de sus etiquetas (se sugiere CC BY 4.0).
