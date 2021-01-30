# Contextualized key-values representation of DICOM datasets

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


## rank_tags chain as an implementation of the "ascending order" rule

In DICOM representations, the attributes shall be ordered in tag ascending order within the base dataset and each sequence item. The items shall be ordered within their sequence. An inambiguous identification of each attribute considered individually implies a rank_tag chain, which concatenates the rank_tags of the successive grounding SQ until the current attribute tag. We separate the rank_tags with dots, exactly like in the notation adopted in the DICOMweb qido service. 

The rank prefix to the tag is the rank of the item in its successive enclosing sequence items. Root tags in the dataset have a 00000001_ rank. The ranking is written in hexadecimal with left zeros padding so that it is always represented with eight characters. For readability, a "_" (underscore) joins the rank prefix to the tag. 

For example, the rank_tag chain 00000001_aaaaaaaa.00000002_bbbbbbbb refers to the attribute tagged bbbbbbbb of the second item of the root sequence attribute tagged aaaaaaaa of the dataset.

An empty item is represented with a tag 00000000.


## The vr suffix
A "-" (hyphen) joins the rank_tag and the value representation with a suffix made of the two capitalized letters of the VR.

With the purpose of being optimized for serialization into binary DICOM, we also materializes each item start, item end and sequence end of the dataset as if they were attributes:
- item start tag=00000000 vr=IQ
- item end tag=FFFEE00D vr=IZ
- SQ end branch=FFFEE0DD tag=00000000 vr=SZ

Example: Sequence with an empty item (represented with a 00000000 tag final dot in the tagchain) and an item with contents (which doesn't require the start item delimiter):
   * 00000001_aaaaaaaa-SQ
   * 00000001_aaaaaaaa.00000001_00000000-IQ
   * 00000001_aaaaaaaa.00000001_FFFEE00D-IZ
   * 00000001_aaaaaaaa.00000002_00000000-IQ
   * 00000001_aaaaaaaa.00000002_bbbbbbbb-LO
   * 00000001_aaaaaaaa.00000001_FFFEE00D-IZ
   * 00000001_aaaaaaaa.FFFEE0DD_00000000-SZ


### Selection of ASCII compound contextualizedKey range
The ASCII compound contextualizedKey range is the primitive way to use ASCII compound contextualizedKey in filters.

* "," (comma) articulates the lower and upper boundaries of a range of tag-paths.
* ".*" (dot asterisk) at the end of a tag chain makes it a "root" which selects all the tagchains starting with this same root. For instance, 00000001_aaaaaaaa.+ selects a complete sequence aaaaaaaa.


### Value formats 
We follow __[Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#table_F.2.3-1)__, with the following exceptions: 
- We represent PN as one string made of segments separated by ^ and = (like in the binary representation).
- Base64 encoded octet-stream are strings
- ```<array/>``` is used for empty or multivalue attributes. 

If the attribute contains one value only, it may be represented with string or a number shorthands:
- ```<string key="">value</string>```
- ```<number key="">value</number>```

If the attribute contains zero value, it is represented as an empty array:
- ```<array key=""/>```

If the attribute contains more than one value, it is represented as an array:
- ```<array key=""><string>value</string><string>value</string></array>```
- ```<array key=""><number>value</number><number>value</number></array>```

All the dicom attributes are always included into a ```<map>```