# Tarea 3 – Procesamiento de Datos con Apache Spark (Batch)

## Descripción de la solución
Este proyecto implementa un flujo de procesamiento por lotes (batch) en PySpark a partir de los archivos `pedidos.csv` y `productos.csv` exportados desde MongoDB. El proceso realiza:
- Limpieza de valores nulos (`dropna`) en campos críticos.
- Conversión de tipos de datos (`cast` a `int` y `double`) y limpieza de espacios en texto (`trim`).
- Cruce relacional (`inner join`) entre `pedidos` y `productos` por código de producto.
- Generación de tablas agregadas por **ciudad**, **estado** y **categoría**.

## Instrucciones de ejecución
1. Abre el cuaderno `.ipynb` en **Google Colab** (o en un entorno local con Python y Apache Spark configurados).
2. Sube los archivos `pedidos.csv` y `productos.csv` al entorno de trabajo.
3. Ejecuta la celda de instalación (`!pip install -q pyspark`) si estás en Colab.
4. Ejecuta la celda de procesamiento en batch para visualizar en consola el conteo de registros limpios (`119`) y las tablas de resultados.
