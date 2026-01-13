existen tres tipos de encapsulación, de los cuales dos son estándares:
- la instancia de imagen única con varios niveles de calidad, cada uno dentro de un fragmento
- el objeto enhanced con varios frames distintos dentro de una única instancia. En este caso, el estándar dictamina que cada fragmento contenga un frame completo.
- nos interesa implementar también un caso especifico de la combinación de ambos tipos como formato de almacenamiento de pacs: HTJ2K multiple tiles para cada frame de un multiframe.

ver (Per-Frame Functional Groups Sequence)[https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.16.html#sect_C.7.6.16].
