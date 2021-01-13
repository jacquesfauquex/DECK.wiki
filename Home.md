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

For the branches we limit for now the maximum number of items in a sequence to the maximum value of an unsigned 32 bit integer (four bytes, written in hexadecimal with values between 00000000 and FFFFFFFF). This could be increased to 4 bytes in the future in case there exist larger sequences of items.

For example: tag chain (aaaaaaaa.bbbbbbbb) branch (00000001.00000002) refers to the attribute tagged bbbbbbbb of the second item of the sequence tagged aaaaaaaa of the dataset.

An empty item is represented with a tag 00000000 (which also optionally represents the start of an item.


## ASCII compound contextualizedKey
**branch** and **tagchain** and **vr** can be concatenated into a single ASCII key. This key is crafted so that when sorted within the dataset, the result follows the correct DICOM order for a serialization. To do so, we build pairs node index and tag united by an "-" (hyphen). All the pairs in the identification of an attribute are chained with a "." (dot). Finally, the concatenation is ended with a suffix "_" (underscore) and the value representation of the attribute (two capitalized letters).

With the purpose of being optimized for serialization into binary DICOM, the ASCII compound contextualizedKey also materializes each item start, item end and sequence end as if they were attributes:
- item start tag=00000000 vr=IQ
- item end tag=FFFEE00D vr=IZ
- SQ end branch=FFFEE0DD tag=00000000 vr=SZ

Example: Sequence with an empty item (represented with a 00000000 tag final dot in the tagchain) and an item with contents (which doesn't require the start item delimiter):
   * 00000001-aaaaaaaa_SQ
   * 00000001-aaaaaaaa.00000001-00000000_IQ
   * 00000001-aaaaaaaa.00000001-FFFEE00D_IZ
   * 00000001-aaaaaaaa.00000002-00000000_IQ
   * 00000001-aaaaaaaa.00000002-bbbbbbbb_LO
   * 00000001-aaaaaaaa.00000001-FFFEE00D_IZ
   * 00000001-aaaaaaaa.FFFEE0DD-00000000_SZ


### Selection of ASCII compound contextualizedKey range
The ASCII compound contextualizedKey range is the primitive way to use ASCII compound contextualizedKey in filters.

* "," (comma) articulates the lower and upper boundaries of a range of tag-paths.
* ".*" (dot asterisk) at the end of a tag chain makes it a "root" which selects all the tagchains starting with this same root. For instance, 1-aaaaaaaa.+ selects a complete sequence aaaaaaaa.

The ASCII tag path is used in the __[JSON representation of a dataset](https://github.com/jacquesfauquex/APath/wiki/APath-JSON-REST-API)__.

### Value formats 
We follow __[Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#table_F.2.3-1)__, with the following exceptions: 
- We represent PN as one string made of segments separated by ^ and = (like in the binary representation).
- Base64 encoded octet-stream are strings
- SQ is not represented as an empty ```<array key=""/>```
- The end of SQ is marked up with a ```<null key=""/>```
- The start of an item is marked up with a ```<boolean key="">true</boolean>```
- The end of an item is marked up with a ```<boolean key="">false</boolean>```

```<array/>``` is used for empty or multivalue attributes. 

If the attribute contains one value only, it may be represented with string or a number shorthands:
- ```<string key="">value</string>```
- ```<number key="">value</number>```

If the attribute contains zero value, it is represented as an empty array:
- ```<array key=""/>```

If the attribute contains more than one value, it is represented as an array:
- ```<array key=""><string>value</string><string>value</string></array>```
- ```<array key=""><number>value</number><number>value</number></array>```

All the dicom attributes are always included into a ```<map>```