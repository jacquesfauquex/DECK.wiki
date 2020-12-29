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

In DICOM representations, the attributes shall be ordered in tag ascending order within the base dataset and each sequence item. The items shall be ordered within their sequence. An inambiguous identification of attribute implies: 
- a tag chain, which concatenates the tags of the successive grounding SQ until the current attribute tag. We separate the tags with dots, exactly like in the notation adopted in the DICOMweb qido service.
- a positional key chain, that we call **"branch"**, indicating the rank of the item in its successive enclosing sequence items. The notation for that follows the one already adopted for referenced nodes in DICOM structured reports. The items are numbered starting with number one. Children nodes keep the number of the parent node, append a dot and the number of the child item. The base level of a dataset is item 1. 

For example: tag chain (aaaaaaaa.bbbbbbbb) branch (1.2) refers to the attribute tagged bbbbbbbb of the second item of the sequence tagged aaaaaaaa of the dataset.

An empty item is represented with a tag 00000000.

## XML representation

**branch**, **tagchain** and explicit **vr** (value representation) are respectively the XML attributes @b, @t and @r of an element DICOM attribute named "a" in a __[xml representation of a dataset](https://github.com/jacquesfauquex/APath/tree/master/xml)__.

In other representations, this triplet may be more difficult to register. For this reason we define an ASCII compound contextualizedKey format.


## ASCII compound contextualizedKey
**branch** and **tagchain** and **vr** can be concatenated into a single ASCII key. This key is crafted so that when sorted within the dataset, the result follows the correct DICOM order for a serialization. To do so, we build pairs tag and corresponding node number united by an "-" (hyphen). All the pairs in the identification of an attribute are chained with a "." (dot). Finally, the concatenation is ended with a suffix "~" (tilde) and the value representation of the attribute (two capitalized letters).

With the purpose of being optimized for future serialization for instance in binary DICOM, the ASCII compound contextualizedKey materializes each item start, item end and sequence end as if they were attributes:
- item start tag=00000000 vr=IQ
- item end tag=FFFEE00D vr=IZ
- SQ end tag=FFFEE0DD vr=SZ
 

Example: Sequence with an empty item (represented with a 00000000 tag final dot in the tagchain) and an item with contents (which doesn't require the start item delimiter):
   * aaaaaaaa-1~SQ
   * aaaaaaaa-1.00000000-1~IQ
   * aaaaaaaa-1.FFFEE00D-1~IZ
   * aaaaaaaa-1.00000000-2~IQ
   * aaaaaaaa-1.bbbbbbbb-2~LO
   * ...

### ASCII compound contextualizedKey range
The ASCII compound contextualizedKey range is the primitive way to use ASCII compound contextualizedKey in filters.

* "_" (underscore) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the tag chain extends the range of selected attributes to the highest possible tagchain sharing the same branch or one of its sub branches and the same tagchain prefix. For instance, 1-aaaaaaaa.+-SQ selects the complete sequence. This is usefull to define the upper limit of ranges of attributes.

The ASCII tag path is used in the __[JSON representation of a dataset](https://github.com/jacquesfauquex/APath/wiki/APath-JSON-REST-API)__.

### Value formats 
We follow Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard, with one exception: PN, which components are represented in only one string made of segments separated by ^ and =.

As far as IS, DS, SV and UV are concerned, we apply the string option in all cases.