# Inflación en Argentina por región y rubro (2016–2026)

Limpieza y análisis del Índice de Precios al Consumidor (IPC) del INDEC, base diciembre 2016 = 100, con datos hasta octubre de 2026.

## Resumen

- **Los precios se multiplicaron por unas 128 veces** entre diciembre de 2016 y octubre de 2026 a nivel nacional.
- **Entre regiones casi no hubo diferencia:** Cuyo fue la región con más inflación y Patagonia la de menos, pero sus índices difieren apenas un 1%.
- **Entre rubros, la diferencia fue grande:** Restaurantes y hoteles subió unas 156 veces, mientras que Prendas de vestir y calzado subió unas 85 veces. Vivienda y servicios básicos subió casi el doble que la ropa.
- **Los saltos más grandes fueron en diciembre de 2023 (25,5%) y enero de 2024 (20,6%)**, y se dieron con fuerza parecida en todas las regiones.

## Preguntas del análisis

1. ¿Qué región tuvo más y menos inflación acumulada desde diciembre de 2016?
2. ¿Qué rubros subieron más y cuáles menos?
3. ¿En qué meses hubo los saltos más grandes, y se dieron igual en todas las regiones?

## Resultados

### 1. Regiones

| Región | Índice (oct. 2026) | Veces que subieron los precios |
|---|---|---|
| Cuyo | 12.882 | 128,8 |
| Noroeste | 12.841 | 128,4 |
| Noreste | 12.800 | 128,0 |
| Pampeana | 12.784 | 127,8 |
| GBA | 12.771 | 127,7 |
| Patagonia | 12.745 | 127,4 |
| **Nacional** | **12.786** | **127,9** |

La inflación fue prácticamente la misma en todo el país.

### 2. Rubros (nacional)

**Los que más subieron:** Restaurantes y hoteles, Vivienda, agua, electricidad y gas, Salud, Alimentos y bebidas no alcohólicas, y Transporte.

**Los que menos subieron:** Prendas de vestir y calzado, Bebidas alcohólicas y tabaco, Equipamiento del hogar, Recreación y cultura, y Comunicación.

Además, los precios **regulados** subieron más que los **estacionales**, y los **servicios** más que los **bienes**.

### 3. Picos mensuales

Los 10 meses con mayor suba se concentraron entre abril de 2023 y abril de 2024. Los dos más fuertes fueron diciembre de 2023 y enero de 2024. En esos meses todas las regiones subieron de forma similar, con diferencias de pocos puntos.

## Limpieza de datos

- **Fuente:** archivo de series históricas del IPC por divisiones, publicado por el INDEC.
- **Formato:** archivo largo, con una fila por rubro, región y mes (14.994 filas).
- **Fechas:** el período venía como número (por ejemplo, 201612) y se convirtió a fecha.
- **Datos faltantes:** los "NA" se trataron como datos faltantes. Las variaciones mensuales e interanuales faltan en los primeros meses, porque no hay período anterior con qué comparar.
- **Descripciones vacías:** el 27,8% de las filas no tenía descripción. Se comprobó que no es un error: corresponden a las agrupaciones "Categorías" y "Bienes y servicios", que se identifican solo por código.
- **Agrupaciones mezcladas:** el archivo combina tres clasificaciones distintas. Para comparar rubros se usaron solo las 12 divisiones COICOP, y las demás se analizaron aparte.
- **Región "Nacional":** es el total del país, no una región. Se excluyó del ranking regional y se usó como referencia.
- **Controles:** no se encontraron duplicados, fechas inválidas, índices negativos ni variaciones fuera de rangos razonables.

## Herramientas

Python, pandas, matplotlib y Jupyter Notebook.

## Archivos

- `analisis-inflacion-argentina.ipynb`: el análisis completo, paso a paso.
- `serie_ipc_divisiones_limpio.csv`: los datos limpios.
- `serie_ipc_divisiones.csv`: los datos originales.
- 
## Autor

Carlos L. · Analista de datos junior · https://www.workana.com/freelancer/2ebbd45a1811308fb2f2f3f5ea591fa6
