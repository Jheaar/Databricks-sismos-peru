# Monitor sísmico del Perú

Pipeline de datos en **Databricks Free Edition** con los sismos registrados por el USGS en el Perú y zonas fronterizas desde 2016.

## Arquitectura

![Arquitectura del monitor sísmico](docs/arquitectura.png)

## Qué aprendí

1. **Databricks como plataforma:** notebooks, tablas, volumes y arquitectura Bronze, Silver y Gold.
2. **Funcionamiento de Jobs:** programar la ejecución diaria de un notebook.
3. **Conexiones a Git y Power BI:** versionar desde una Git folder y conectar el SQL Warehouse con un token.

## Fuente

[USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/). Área consultada: latitud -18.5 a 0, longitud -81.5 a -68.5.
