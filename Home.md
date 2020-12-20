# Ordered **contextualized key-values** representation of DICOM datasets

## Background

DICOM binary metadata format improves the basic key/value paradigm in three axes:

* the attributes are orderered within lists in function of 4-bytes tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root of an array of enclosed ordered lists of attributes

A translation of the binary model into XML facilitated the discrete access to any attribute of the root ordered list, or of enclosed ones, thanks to XPath.

Another translation of the binary model into JSON simplified the parsing of subsets of metadata in QIDO responses using ecmascript (javascript) and the many other languages which support maps (also called associative array, or dictionary).

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntax. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginning and end tags, etc) by textual markup, which allows to inherit and replicate the capacity to associate multiple values to a key and the encapsulation mechanism of sequences and items.

The eventual multiplicity of values for a key was made explicit, but the encapsulation context was not. We aim at making the latter explicit too for each attribute, so that each attribute might be individually related to the corresponding semantic node defined in the tree object model of part 3 of the standard. We call this new representation **"contextualizedKey-values"**.

The contextualizedKey-values representation can be translated back and forth from and to binary, XML and JSON representations.


## Tags in ascending order

In DICOM representations, the attributes shall be ordered in tag ascending order. Unfortunately, when serialized, the order is disrupted by encapsulated ordered lists containing attributes of lower tag than the current tag in the root list. The contextualizedKey-values representation repairs this flaw in design thanks to positional context and contextualizedKey available in each attribute and allow for fast discrete access to attributes or range of attributes at whichever level of encapsulation.

The attribute order is a function of two keys applied successively:
- first, a positional key chain, that we call **"branch"**, indicating the rank of the item in its successive enclosing sequence items. The notation for that was already defined for referenced nodes in DICOM structured reports. The items are numbered starting with number one. Children nodes keep the number of the parent node, append a dot and the number of the child item. The base level of a dataset is item 1. 
- second, a tag chain, that we call **"tagchain"** with the current attribute prefixed by the tags of its grounding SQ, all of them separated by dots, like in the positional key.

For example: pos(1.2) tag(aaaaaaaa.bbbbbbbb) refers to the attribute bbbbbbbb of the second element of the sequence in the base item of the dataset.


## XML representation

**branch**, **tagchain** and explicit **vr** (value representation) are respectively the XML attributes @b, @t and @r of an element DICOM attribute named "a" in a __[xml representation of a dataset](https://github.com/jacquesfauquex/APath/tree/master/xml)__.

In other representations, this triplet may be more difficult to register. For this reason we define an ASCII compound contextualizedKey format.


## ASCII compound contextualizedKey
**branch** and **tagchain** and **vr** can be concatenated into a single ASCII string with an "-" (hyphen).

Example: Sequence with an empty item (represented with a final dot in the tagchain) and an item with contents (which doesn't require the start item delimiter):
   * 1-aaaaaaaa-SQ
   * 1.1-aaaaaaaa.-
   * 1.2-aaaaaaaa.bbbbbbbb-LO


### ASCII compound contextualizedKey range
The ASCII compound contextualizedKey range is the primitive way to use ASCII compound contextualizedKey in filters.

* "_" (underscore) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the tag chain extends the range of selected attributes to the highest possible tagchain sharing the same branch or one of its sub branches and the same tagchain prefix. For instance, 1-aaaaaaaa.+-SQ selects the complete sequence. This is usefull to define the upper limit of ranges of attributes.

The ASCII tag path is used in the __[JSON representation of a dataset](https://github.com/jacquesfauquex/APath/wiki/APath-JSON-REST-API)__.

### Value formats 
We follow Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard, with one exception: PN, which components are represented in only one string made of segments separated by ^ and =.

As far as IS, DS, SV and UV are concerned, we apply the string option in all cases.