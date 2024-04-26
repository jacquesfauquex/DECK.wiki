# studydicm2dckv

studydicm2dckv es una extension de dicm2dckv. 
[dicm2dckv](https://github.com/jacquesfauquex/DICOM_contextualizedKey-values/wiki/dicm2dckv) define los key-value para registrar una instancia DICOM. studydicm2dckv agrega la posibilidad de registrar todas las instancias de un estudio DICOM dentro de un único listado de key-value.

Se logra vía un prefijo de 8 bytes a cada key, prefijo que permite identificar la serie y la instancia a la cual se refiere el resto del key relativo al atributo.

Se agregan, además, unos key-value sintéticos, de descripción resumida del contenido del estudio y de deduplicación de información de nivel estudio y serie.

Los nuevos keys sintéticos empiezan con dos bytes (correspondiente al grupo de un atributo común) que no se encuentran en ningun atributo DICOM y son así perfectamente distinguibles de ellos. Los prefijos usados son:

- 00 00 00 00 XX XX YY YY : un key por serie, que la describe (series description en value)
- 00 01 00 00 00 00 00 00 : atributos de nivel patient y study comunes a todas las instancias del estudio
- 00 03 XX XX YY YY 00 00 : atributos de nivel serie comunes a todas las instancias de la serie
- 00 05 XX XX YY YY ZZ ZZ : atributos propios de una instancia

XX XX : short litte endian código que corresponde al sop class uid (00 00 = cdaencapsulated)
YY YY : short litte endian -32768 <> +32767 correspondiente al nro de serie. Si no existe, se crea uno negativo 0x8000 (-32768 está reservado para cdaencapsulated solicitud.0x8001,2,... reservados para CDA de informe
ZZ ZZ : short litte endian -32768 <> +32767 correspondiente al nro de instancia
