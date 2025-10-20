# mysql schema

In comparison to classic PACS DB, this schema:
- concatenates patient and study in the E table
- stores encapsulated objects (cda, pdf), gsps, kos, sr, ... at series level, table S
- registers stacks, GSPS and KOS as groups of frames related to the series in the G table

## Principles of design

- No disambiguation at reception. Studies are stored with the exact metadata received. No patient or study reconciliation is performed at reception. Disambiguation is performed asynchronously by specialized processes
- No data duplication. When a data deserves its own column in the table, it shall not be duplicated in the leftover column. For example, PatientID or StudyInstanceUID.
- Propietary data is considered undesirable and kept in a leftover file. Except for series which consist of non image objects cda, pdf, gsps, kos, sr, ..., because there is no mount point for these objects
- everything is kept in explicit endian 
- everything is kept charset in UTF-8, ready for web use. The attribute 00080005 is only indicative of which charset was used originally
- all the pixels are coded in HTJ2K.
