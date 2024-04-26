# visualizador dicm2dckv

dicm2dckv permite acceso granular y rapido a cualquier atributo de cualquier instancia de un estudio. El paradigma es muy diferente del de los pacs tradicionales, que tienen unos atributos copiados a índice y necesidad de leer el archivo de cada instancia para encontrar los otros atributos necesarios a la visualización.

DICOMweb fue diseñado para coexistir con PACS tradicionales. Es muy ineficiente, salvo implementación muy sofisticada de los metodos rest metadata y bulkdata. Aún así, se transfiere al visualizador :
- más datos de lo necesario, 
- un mismo dato varias veces,
- los datos de pixeles tales cuales, sin posibilidad de progresión con layers de calidad

studydckv, formato kv de almacenamiento de datos dentro de un pacs de nueva generación fue diseñado para optimizar todos estos aspectos.

La delimitación qido / wado dentro de un estudio desaparece. Todos los pedidos rest de studydckv piden especificamente un conjunto de atributos (incluyendo o no los pixeles) y no reciven nada más. Además el formato studydckv tiene por separado 4 layers de calidad para mostrar la imagen como miniatura, baja resolución, alta resolución y sin pérdida. Se puede bajar solo el nivel bajo y luego los niveles adicionales, sin volver a bajar el nivel base.