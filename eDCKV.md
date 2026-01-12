eDKV soporta la subdivisión transversal de la lista de atributos en varias listas que corresponden a categorias. Es posible reunificar las categorías dentro de una única lista key-value.

# formato

Formalmente, los keys eDKV son derivadas de los keys DCKV mediante prefijo (PREF) de 8 bytes, que identifica la serie y la instancia a la cual se refiere el resto del key.

```
DCKV:       (SQIT)* ATRC
eDKV:  PREF (SQIT)* ATRC
```

Además de permitir la coexistencia de atributos de instancias distintas, el prefijo loa clasifica por familias transversales a las instancias.

ssSSSS iiIIII FFFF

ss:
- index 1-255 of the series with same number but distinct UID
- index = 0 means attribute of study level

ii:
- index 1-255 of the instance with same number but distinct UID
- index = 0, means attribute of series level

FFFF:
- index 1-FFFE of the frame
- index = 0  means instance level
- index = FFFF  means PRIVATE


Nota explicativa : existen tres tipos de encapsulación, de los cuales dos son estándares:
- la instancia de imagen única con varios niveles de calidad, cada uno dentro de un fragmento
- el objeto enhanced con varios frames distintos dentro de una única instancia. En este caso, el estándar dictamina que cada fragmento contenga un frame completo.
- nos interesa implementar también un caso especifico de la combinación de ambos tipos como formato de almacenamiento de pacs: HTJ2K multiple tiles para cada frame de un multiframe.

ver (Per-Frame Functional Groups Sequence)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.16.html#sect_C.7.6.16].
