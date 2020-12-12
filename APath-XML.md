# APath XML

The conceptual, positional and data type of the attribute path need not be concatenated in representation XML. They can be separated as attributes of an xml element.

The XML representation of APath should be designed in a way which simplifies :
- the use of xsd schema for contents validation
- the use of xquery for data exploration
- the use of xslt for transformation

We chose a three nodes depth structure:
- root node <dicom> where references to a reference schema is defined for the whole structure
- dicom attribute node <a> which contains the @positional, @conceptual and @type xml attributes. We also use empty attributes for the markup of the end of a SQ and the start and end of an item with the goal of simplifying eventual dicom binary serialization.
- value node named according to the @type of the dicom attribute. This allows empty or multivalued attributes. Each kind of value is typed and its content can be verified for type compliance.

Example:

```
<?xml version="1.0" encoding="UTF-8"?>
<dicom 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://xmldicom.opendicom.com xmldicom.xsd"
    xmlns="http://xmldicom.opendicom.com"    
    >
    <a p="1" c="00000000" t="AE"><AE>1234567890123456</AE></a>    
    <a p="1" c="00000001" t="AS"></a>
</dicom>
```



