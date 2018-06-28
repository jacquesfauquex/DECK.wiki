# APath
Ordered key-value representation of DICOM instances for big data and machine learning

## Background

DICOM binary metadata format improves the basic key/value paradigma in three axis:

* the attributes are orderered within lists in function of 4-byte tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root for for an array of enclosed ordered lists of attributes

A traduction of the binary model into XML opened up a kind of discrete access to any attribute thanks to XPath. The XML schema also introduced an alternative indexing by means of keywords.

Another traduction of the binary model into JSON simplified the parsing of subsets of metadata in QIDO responses from ecmascript (javascript) and similar lenguajes.

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntaxis. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginnning and end tags, etc) by textual markup.

Data typing is also simplified with the use of generic text-based types: UTF-8 string, base64 UTF-string and number instead of the gran variety of DICOM binary data types. The original datatype name is written as a property of the attribute in order to facilitate backward translation to binary.

No doubt these new representations were great improvement for human readability and use over the web.

But on the other hand, text tags and keywords, text markup, the additional layer of JSON object description and generic datatypes are counter productive for big data and machine learning tasks, which are performed orders of magnitude faster on size- and indexation- optimized flat key-value ordered lists.

For big data and machine learning, we created a new representation called APath (Attribute Path) which represents the DICOM instance as an ordered flat key-value list. The asonance of APath with XPath is on purpose.

The APath representation can be translated  back and forth from and to binary, XML and JSON representations.