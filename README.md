# Análisis exploratorio de hoteles y pisos turísticos

¿Qué diferencias de precio se observan entre los tipos de alojamiento de Madrid? ¿Qué proporción de las reservas hoteleras terminó en cancelación?

## Resumen de los datos

En hoteles se registraron **44 224 cancelaciones** entre 119 390 reservas con estado 0 o 1 (37,0%).

| Tipo de alojamiento en Madrid | Precios válidos | Mediana del precio |
|---|---:|---:|
| Alojamiento entero | 13561 | 174,00 |
| Habitación privada | 5059 | 74,00 |
| Habitación compartida | 136 | 27,00 |

El archivo de Madrid contiene 23109 filas. Para esta tabla se toman los precios numéricos positivos en la unidad del fichero original, antes de depurar duplicados. Solo se muestran categorías con al menos 30 precios válidos. Los precios anunciados no indican cuánto se pagó por una estancia.

## Recorrido del análisis

El [cuaderno de Python](eda_turismo.ipynb) examina por separado las reservas hoteleras y los anuncios turísticos. Primero revisa los tipos de datos, los valores ausentes y los duplicados. Después estudia las distribuciones, los valores atípicos y las diferencias entre grupos con pandas y Matplotlib. Las reservas y los anuncios representan unidades de análisis distintas.

## Cómo reproducir el análisis

Los datos proceden del material de formación. Para proteger la información de los anfitriones, el repositorio incluye el código y omite los registros individuales y las salidas guardadas. Si tienes acceso a los ficheros del ejercicio, crea la carpeta `datos` junto al cuaderno y coloca en ella ambos archivos.

| Archivo local | Contenido |
|---|---|
| `datos/hoteles.csv` | Reservas hoteleras y estado de cancelación |
| `datos/airbnb_madrid.csv` | Anuncios de alojamiento en Madrid |

Desde la carpeta del proyecto, ejecuta en PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab eda_turismo.ipynb
```

Ejecuta las celdas en orden. Antes de compartir cambios, borra las salidas del cuaderno para evitar publicar filas individuales.

Proyecto formativo de [@benialcala1998-dot](https://github.com/benialcala1998-dot).
