# APath
Ordered key-value representation of DICOM instances for big data and machine learning

## Background

DICOM metadata format improves the basic key/value paradigma in three axis:

* the attributes are orderered within lists in function of 4-byte tags identifying each attribute.
* the attributes can be multivalued,
* the lists support recursivity of composition.

A traduction of the model into XML opened up a kind of discrete access to specific metadata in the depth of recursive compositions thanks to XPath. The characteristics of the XML schema also introduced an alternative indexing by means of keywords.

Another traduction of the model into JSON simplified the parsing of subsets of metadata in QIDO responses from ecmascript (javascript) and similar lenguajes.

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntaxis. They replace the binary structuring length information, paddings, item and sequence beginnning and end tags by textual markup.

Data typing is also simplified with the use of generic text-based types: UTF-8 string, base64 UTF-string and number instead of the gran variety of DICOM binary data types. The original datatype name is written as a property of the attribute in order to facilitate backward translation to binary.

No doubt these new representations were great improvement for human readability and use over the web.

But on the other hand, text tags and keywords, text markup, the additional layer of JSON object description and generic datatypes are counter productive for big data tasks (for instance machine learning), which are performed orders of magnitude faster on size- and indexation- optimized flat key-value ordered lists.

For big data and machine learning, we created a new representation called APath (Attribute Path) which represents the DICOM instance as a flat key-value list. The asonance of APath with XPath is on purpose.

APath representation can be translated  back and forth to and from binary, XML and JSON representations.