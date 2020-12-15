# DICOM APath
Ordered contextualizedKeys-values representation of DICOM instances

## Background

DICOM binary metadata format improves the basic key/value paradigm in three axes:

* the attributes are orderered within lists in function of 4-bytes tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root of an array of enclosed ordered lists of attributes

A translation of the binary model into XML facilitated the discrete access to any attribute of the root ordered list, or of enclosed ones, thanks to XPath. The XML schema also introduced an alternative indexing by means of keywords, which are not ordered alphabetically within the ordered list.

Another translation of the binary model into JSON simplified the parsing of subsets of metadata in QIDO responses using ecmascript (javascript) and the many other languages which support maps (also called associative array, or dictionary).

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntax. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginning and end tags, etc) by textual markup, which allows to inherit and replicate the capacity to associate multiple values to a key and the encapsulation mechanism of sequences and items.

The eventual multiplicity of values for a key was made explicit, but the encapsulation context was not. We aim at making the latter explicit too for each attribute, so that each attribute might be individually related to the corresponding semantic node defined in the tree object model of part 3 of the standard. We call this new representation contextualizedKey-values.

The contextualizedKey-values representation can be translated back and forth from and to binary, XML and JSON representations.

## Tags in ascending order
In DICOM representations, the attributes shall be ordered in tag ascending order. Unfortunately, in serialized representations, the order is disrupted by the enclosure of encapsulated ordered lists containing attributes of lower tag than the current tag in the root list. The contextualizedKey-values representation will repair this flaw in design thanks to positional context and contextualizedKey available in each attribute and allow for fast discrete access to attributes or range of attributes.

The attribute order in a serialization is a function of two keys applied successively:
- first a positional key chain indicating the rank of the item in the sequence in the depth of the encapsulation. The notation for that was already defined for reference nodes in structured reports. The nodes are numbered starting with number one. Children nodes keep the name number of the parent node, and append a dot and the number of the node. The base level of a dataset is item 1. 
- second a tag chain with ground SQ attributes followed by the attribute, 
### ASCII tag path
The tag paths in APath can be written in ASCII or in binary. An ASCII tag path is represented as follows:

* Encapsulated attributes are treated in accordance to the DICOM QIDO-RS filter format, which defines AAAAAAAA.BBBBBBBB as the attribute designed by tag BBBBBBBB included in the (first) item of sequence designed by tag AAAAAAAA; An APath starts with a "." (dot) 
* AAAAAAAA.BBBBBBBB represents the complex concept of the attribute, but not its place within an item or a list of values. We append the latter information with a "-" (hyphen) after the conceptual part. For instance AAAAAAAA.BBBBBBBB-2.1 means the first value of attribute BBBBBBBB of item 2 of the sequence AAAAAAAA;
* The data type is appended with a "_" (underscore). The information relative to the datatype comes last, after the conceptual part and the eventual positional part.

* Start and end tag are used to delimitate sequences and items, with the exception of empty sequences or items.
   * An empty sequence is represented AAAAAAAA.BBBBBBBB-1.1.0 without end tag.
   * An empty item is represented AAAAAAAA.BBBBBBBB-1.1.1 without end tag.

   * An defined length sequence is converted to undefined with end tag

   * The start tag of an undefined sequence is AAAAAAAA.BBBBBBBB.-1.1
   * An end sequence tag is represented AAAAAAAA.BBBBBBBB.fffee0dd-1.1

   * A start item tag is represented AAAAAAAA.BBBBBBBB.-1.1.1
   * An end item tag is represented AAAAAAAA.BBBBBBBB.fffee00d-1.1.1

### some reflexions on the ASCII tag path
* The tag path relates the attribute not only to its syntactical definition in part 6 of the standard, but also to its complete semantics (including participation in Information Object Definition, Information Element and Module of Information) as defined in part 3 of the standard.

* The URL safe which were chosen allow the use of a tag path without escaping within an URL.

* The name structure makes it a valid name for an xml document

* The ASCII value of the separators and alphanumeric segments make sure that when a clasification occurs, the primary conceptual and secundary positional orders are respected both at the same time in the tag path.

* A DICOM instance is represented in APath as one flat indexed collection. This allows the use of very efficient algorithms, including binary tree, in the search of a specific attribute.

### ASCII tag path range
The tag path range is the primitive way to use tag-paths in filters.

* "!" (exclamation mark) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the conceptual part of an upper boundary limit pushes the limit up to the highest possible tag path sharing that root. For instance -AAAAAAAA.+ is an upper boundary which will include AAAAAAAA.BBBBBBBB
* When there is nothing after the hyphen or no hyphen at all, the parser creates an implicit upper bound equal to the lower one followed by ".+"

00100010 is equal to .00100010.+ This include every posible tag-path pointing to the patient name

    * 00100010 (concept)
    * 00100010-1 (concept+position)
    * 00100010-1_PN (concept+position+datatype)
    * 00100010_PN (concept+datatype)

* .+ alone means a range including all tag-paths of the dataset.

It is worth observing that this syntaxis is regex-friendly. All but the dots are normal characters. Dot represents any character at this position in the tag-path. Dot plus captures everything.

The ASCII tag path is used in a __[JSON representation](https://github.com/jacquesfauquex/APath/wiki/APath-JSON-REST-API)__ and is the base of a __[XML representation](https://github.com/jacquesfauquex/APath/wiki/APath-XML)__ of dicom datasets.

### Binary tag path
The ASCII tag path can be represented in a savvy binary variant.

* Simple tag path are represented by one or more sequence(s) of 4 bytes. For instance, .00101002.00100020 would be represented by the bytes 0x00 0x10 0x10 0x02 0x00 0x10 0x00 0x20. This representation is independent of big or little endings which apply to short of long numeric values.
* In case the tag path also contains a positional part, we append a byte 0xFF and then the positional part as one or more sequence(s) of 4 bytes, Each of the groups of 4 bytes correspond to the same group in the conceptual part and is written as big endian 4 bytes unsigned integer, that is with the most significative bytes first.
* If the tag path ends with the datatype, the binary variant ends also with the two bytes corresponding to the ascii representation of the datatype.

This binary variant allows clasification performed on the whole tag path read from left to right without the need to pay attention to what belongs to the conceptual part, positional part or datatype one. There is also no need to invert the order of any group of bytes (because we write the positional part using big endian order.

The length of the binary variant tag path indicates the presence or not of the positional and datatype parts. After division by 4: 

* modulo 0 indicates that it is purely conceptual
* modulo 1 indicates that half of it is conceptual and half of it is positional (with a 0xFF inbetween)
* modulo 2 indicates that it is conceptual and ends with two bytes informing of the data type
* modulo 3 indicates that it ends with two bytes informing of the data type and is made of two parts separated by FF for the conceptual and positional information in the tag-path.

## Values
value formats follow Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard, with one exception: PN, which components are represented in only one string made of segments separated by ^ and =.