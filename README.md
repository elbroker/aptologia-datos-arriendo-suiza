# Datos abiertos de arriendo y alquiler de vivienda en Suiza
*Open rent housing data for Switzerland*

[Español](#español) · [English](#english)

## Español

Datos abiertos de Aptología (https://www.aptologia.com), con licencia **CC BY 4.0**. Datos abiertos de arriendo y alquiler de vivienda en Suiza. Hay 77 estudios de origen y **cada fila trae `estudio_url`**, el enlace al estudio exacto en aptologia.com. El archivo `ESTUDIOS.csv` lista todos los estudios del repositorio con su título y periodo.

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `data/avisos_duplicados.csv` · `.parquet` | Avisos duplicados e inmuebles únicos | 9 | `lugar`, `operacion`, `avisos`, `inmuebles_unicos`, `copias`, `inmuebles_repetidos`, `inmuebles_multisitio`, `pais`, `estudio_url`, `periodo` |
| `data/comparaciones_alquiler.csv` · `.parquet` | Comparaciones de alquiler entre lugares (una fila por lugar, sin repetir) | 20 | `lugar`, `pais`, `operacion`, `n`, `mediana_usd`, `mediana_m2_usd`, `mediana_ppa`, `estudio_url`, `periodo` |
| `data/indice_precios.csv` · `.parquet` | Índice de precios: mediana, cuartiles y precio por m² por tipo de inmueble | 45 | `lugar`, `operacion`, `tipo`, `n`, `mediana_local`, `p25_local`, `p75_local`, `mediana_usd`, `mediana_m2_local`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/precio_por_habitaciones.csv` · `.parquet` | Precio mediano según número de habitaciones | 47 | `lugar`, `operacion`, `habitaciones`, `n`, `mediana_local`, `mediana_usd`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/precio_por_tamano.csv` · `.parquet` | Precio mediano y por m² según rango de área | 36 | `lugar`, `operacion`, `rango_m2`, `n`, `mediana_local`, `mediana_m2_local`, `mediana_usd`, `moneda`, `pais`, `estudio_url`, `periodo` |
| `data/rentabilidad_bruta.csv` · `.parquet` | Rentabilidad bruta del alquiler (arriendo por m² frente a venta por m²) | 1 | `lugar`, `n_arriendo_m2`, `mediana_arriendo_m2_usd`, `n_venta_m2`, `mediana_venta_m2_usd`, `rentabilidad_bruta_pct`, `pais`, `estudio_url`, `periodo` |
| `data/tiempo_publicado.csv` · `.parquet` | Días que permanece publicado un aviso | 7 | `lugar`, `operacion`, `n_retirados`, `mediana_dias`, `p25_dias`, `p75_dias`, `pct_7d`, `pct_30d`, `pais`, `estudio_url`, `periodo` |

Cada tabla está en CSV (UTF-8) y en Parquet.

### Columnas
- `estudio_url`: URL del estudio exacto en aptologia.com / exact study URL on aptologia.com
- `periodo`: periodo de los datos / reference period
- `pais`: país / country
- `lugar`: lugar (barrio, ciudad o país) / place
- `n`: avisos únicos en la muestra / unique listings in the sample
- `mediana_local`: mediana del precio pedido en moneda local / median asking price, local currency
- `mediana_usd`: mediana en dólares / median in US dollars
- `mediana_m2_local`: mediana por m² en moneda local / median per m², local currency
- `mediana_ppa`: mediana ajustada por poder de compra (dólares internacionales) / PPP-adjusted median
- `moneda`: código de moneda / currency code
- `operacion`: alquiler o venta / rent or sale
- `rentabilidad_bruta_pct`: rentabilidad bruta anual en % / annual gross yield, %

### Metodología
Los precios salen de avisos públicos de arriendo y venta (precios pedidos, no de cierre). Se publican medianas, y una cifra solo aparece con al menos 30 avisos únicos (100 para ciudades y países en los indicadores generales). Detalle: https://www.aptologia.com/datos/metodologia

### Estudios de ejemplo
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-basel-suiza
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-bern-suiza
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-ginebra-suiza
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-lausanne-suiza
- https://www.aptologia.com/estudios/avisos-duplicados-alquiler-lugano-suiza

### Cómo citar
Fuente: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). Incluye el archivo `CITATION.cff`. Cuando uses una cifra, enlaza el `estudio_url` de su fila.

## English

Open data from Aptología (https://www.aptologia.com), licensed **CC BY 4.0**. Open rent housing data for Switzerland. It draws on 77 source studies and **every row carries `estudio_url`**, the link to the exact study on aptologia.com. `ESTUDIOS.csv` lists every study in this repository with its title and period.

| File | Content | Rows |
|---|---|---|
| `data/avisos_duplicados.csv` · `.parquet` | Duplicate listings and unique properties | 9 |
| `data/comparaciones_alquiler.csv` · `.parquet` | Rent comparison figures per place (one row per place, no repeats) | 20 |
| `data/indice_precios.csv` · `.parquet` | Price index: median, quartiles and price per m² by property type | 45 |
| `data/precio_por_habitaciones.csv` · `.parquet` | Median price by number of bedrooms | 47 |
| `data/precio_por_tamano.csv` · `.parquet` | Median price and price per m² by size range | 36 |
| `data/rentabilidad_bruta.csv` · `.parquet` | Gross rental yield (rent per m² versus sale price per m²) | 1 |
| `data/tiempo_publicado.csv` · `.parquet` | Days a listing stays posted | 7 |

Each table ships as CSV (UTF-8) and Parquet.

### Methodology
Prices come from public rent and sale listings (asking prices, not closing prices). Medians are published, and a figure only appears with at least 30 unique listings (100 for cities and countries in the general indicators). Details: https://www.aptologia.com/datos/metodologia

### How to cite
Source: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). See `CITATION.cff`. When you use a figure, link the `estudio_url` of its row.

Datos y estudios / Data and studies: https://www.aptologia.com/estudios
