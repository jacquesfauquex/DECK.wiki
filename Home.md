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
- first, a positional key chain indicating the rank of the item in its successive enclosing sequence. The notation for that was already defined for reference nodes in structured reports. The items are numbered starting with number one. Children nodes keep the number of the parent node, and append a dot and the number of the child item. The base level of a dataset is item 1. 
- second, a tag chain with the current attribute prefixed by the tags of its grounding SQ, all of them separated by dots, like in the positional key.

For example: pos(1.2) tag(aaaaaaaa.bbbbbbbb) refers to the attribute bbbbbbbb of the second element of the sequence in the base item of the dataset.

pos, tag y vr (value representation) shall be separate properties of an element in an __[xml representation of a dataset](https://github.com/jacquesfauquex/APath/tree/master/xml)__.

But in other cases this triplet may be more difficult to use. For this reason we define an ASCII compound contextualizedKey format.
 
## ASCII compound contextualizedKey
The two keys can be concatenated into a single ASCII string. To do so, we join the positional part al tag chain with an hyphen. In our example, the string would be '1.2-aaaaaaaa.bbbbbbbb'. 

We append a third component which has no consequence on attributes order but confirms the value representation of the attribute.

Example: Sequence with an empty item and an item with contents
   * 1-aaaaaaaa-SQ
   * 1.1-aaaaaaaa-
   * 1.2-aaaaaaaa-
   * 1.2-aaaaaaaa.bbbbbbbb-LO


### ASCII tag path range
The tag path range is the primitive way to use tag-paths in filters.

* "_" (underscore) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the conceptual part of an upper boundary limit pushes the limit up to the highest possible tag path sharing that root. For instance aaaaaaaa.+ is an upper boundary which will include aaaaaaaa.bbbbbbbb

The ASCII tag path is used in a __[JSON representation](https://github.com/jacquesfauquex/APath/wiki/APath-JSON-REST-API)__.

### Value formats 
We follow Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard, with one exception: PN, which components are represented in only one string made of segments separated by ^ and =.

As far as IS, DS, SV and UV are concerned, we decided to apply the string option in all cases.