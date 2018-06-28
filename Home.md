# APath
Ordered key-value representation of DICOM instances for big data and machine learning

## Background

DICOM binary metadata format improves the basic key/value paradigma in three axis:

* the attributes are orderered within lists in function of 4-byte tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root for for an array of enclosed ordered lists of attributes

A traduction of the binary model into XML opened up a kind of discrete access to any attribute thanks to XPath. The XML schema also introduced an alternative indexing by means of keywords.

Another traduction of the binary model into JSON simplified the parsing of subsets of metadata in QIDO responses from ecmascript (javascript) and the many other languages which support (map, also called associative array, o dictionary).

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntaxis. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginnning and end tags, etc) by textual markup.

Data typing is also simplified with the use of generic text-based types: UTF-8 string, base64 UTF-string and number instead of the gran variety of DICOM binary data types. The original datatype name is written as a property of the attribute in order to facilitate backward translation to the binary representation.

No doubt these new representations were great improvement for human readability and use over the web.

But on the other hand, text tags and keywords, text markup, the additional layer of JSON object description and generic datatypes are counter productive for big data and machine learning tasks, which are performed orders of magnitude faster on size- and indexation- optimized flat key-value ordered lists.

For big data and machine learning, we created a new representation called APath (Attribute Path) which represents the DICOM instance as an ordered flat list of key-value pairs. The asonance of "APath" with "XPath" is on purpose.

The APath representation can be translated  back and forth from and to binary, XML and JSON representations.

## Tags in ascending order
In DICOM representations, the attributes shall be ordered in ascending order. This rule is currently originating some benefits:

* group 2 comes first,
* text encoding is defined before any other attributes in the dataset,
* from a specific location in the stream, a parser knows if another tag is to be found before the current one or after it,
* pixels come last.

We found it to be too little benefits. We believe that this requirement is excelent for fast discreet access to attributes or range of attributes, which is a pre-condition for efficient big data work. We just need to define the representation which makes better use of this rule. APath (=AttributePath), of which the fundamental variant it the "ascii tag-path", is designed with this objective as its main motivation.

### ascii tag-path 
An ascii tag-path is represented as follows:

* Encapsulated attributes are treated in accordance to the DICOM QIDO-RS filter format, which defines aaaaaaaa.bbbbbbbb as the attribute designed by tag bbbbbbbb included in the (first) item of sequence designed by tag aaaaaaaa;
* aaaaaaaa.bbbbbbbb represents the complex concept of the attribute, but not its place within an item or a list of values. We append the latter information with a $ (dollar) after the conceptual part. For instance aaaaaaaa.bbbbbbbb$2.1 means the first value of attribute bbbbbbbb of item 2 of the sequence aaaaaaaa;
* In many cases the sequence contains a unique item containing a monovalued attribute. In theses cases, the appendix may be omitted. For instance aaaaaaaa.bbbbbbbb equals aaaaaaaa.bbbbbbbb$1.1;
* about the data type may be appended following a ~ (tilde). The information relative to the datatype comes last, after the conceptual part and the eventual positional part. This appendix is optional, unless:
** the attribute is the sequence itself (which may be empty),
** the attribute is an item itself (which may be empty) of the sequence,
** the attribute in the dictionary DICOM supports more than one data type,
** the attribute is not present in the dictionary DICOM.
* The sequence start tag is represented with a zero in the positional part and a datatype "SQ". Its  corresponding value is an "" (empty string). For instance, aaaaaaaa$0~SQ). This markup is necessary in order to register an empty sequence type 2. If in the dataset there is no aaaaaaaa$1~SQ, then the value for the sequence is the "" corresponding to aaaaaaaa$0~SQ, meaning empty sequence.
* In the same way, the item start tag is represented with its item number in the positional part and the datatype "SQ". Its corresponding value is "" (empty string). For instance, aaaaaaaa$1~SQ (1 being the number of the item). If in the dataset there are no aaaaaaaa.bbbbbbbb$1.1 (empty item), then the value for the item is the "" corresponding to aaaaaaaa$1~SQ, meaning empty item.

The URL safe and URL sub-delim characters used mean that a tag-path can be used within an URL.

The ASCII value of the separators, together with the alphanumeric segments, make sure that when a binary or ASCII clasification occurs, the primary conceptual and secundary positional orders are respected both at the same time.

When the path is written in ASCII, it is possible to substitute the tags by the corresponding keywords, to make the path more legible (second variant of the APath). Doing so, the path gets much larger and less adequate for searching functions. But it is perfectly reasonable to leave the choice to the user, and then on the server side, to translate keywords into tags in order to beneficiate from searches on ordered tag-path lists.

### ascii tag-path range
The tag-path range is the primitive way to use tag-paths in filters.

* "-" (hyphen) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the conceptual part of an upper boundary limit pushes the limit up to the highest descendent the upper boundary. For instance -aaaaaaaa.+ is an upper boundary which will include aaaaaaaa.bbbbbbbb
* When there is nothing after the hyphen or no hyphen at all, the parser creates an implicit upper bound equal to the lower one followed by ".+"

00100010 is equal to 00100010.+ This include every posible tag-path pointing to the patient name

** 00100010 (concept)
** 00100010$1 (concept+position)
** 00100010$1~PN (concept+position+datatype)
** 00100010~PN (concept+datatype)

* ".+" alone means a range including all tag-paths of the dataset.

It is worth observing that this syntaxis is regex-friendly. All but the dot are normal characters. Dot represents any character but is always in the same position in any tag-path. Dot plus captures everything until a $ or a ~ appears in the string.

### Binary APath
The same tag path can be represented in a savvy binary variant as a byte string.
