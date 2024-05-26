# eDCKV

## eDCKV es DCKV con un prefijo SCFI. 

[DCKV](https://github.com/jacquesfauquex/DCKV/wiki) defines los key-value para registrar una instancia DICOM. eDCKV agrega la posibilidad de registrar todas las instancias de un estudio DICOM dentro de un único listado de key-value.

Se logra vía un prefijo de 8 bytes agregado a cada key, que permite identificar la serie y la instancia a la cual se refiere el resto del key.

- SS SS CC CC FF FF II II : atributos propios de una instancia

SS SS : short litte endian -32768 <> +32767 correspondiente al nro de serie. Si no existe, se crea uno negativo 0x8000 (-32768 está CC CC : short litte endian código que corresponde al sop class uid (00 00 = cdaencapsulated)
FF FF :reservado para cdaencapsulated solicitud.0x8001,2,... reservados para CDA de informe
II II : short litte endian -32768 <> +32767 correspondiente al nro de instancia

## metadata addicional

Dentro de la base de datos del estudio se agregan, además, unos key-value de descripción y deduplicación de información de niveles estudio y serie.

Los nuevos keys empiezan con dos bytes que no se encuentran en ningun atributo DICOM. Los prefijos usados son:

- 00 00 00 00 SS SS CC CC : un key por serie, que la describe (series description en value)
- 00 00 00 00 00 00 00 00 : atributos de nivel patient y study, comunes a todas las instancias del estudio
- 00 01 SS SS CC CC 00 00 : atributos de nivel serie comunes a todas las instancias de la serie
