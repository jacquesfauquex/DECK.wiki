# DICOM Contextualized Key-Values (DCKV) representation of DICOM datasets

## Background

DICOM binary metadata format improves the key/value paradigm of any basic metadata in three axis:

* the attributes are orderered within lists in function of 4-bytes tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root of an array of enclosed ordered lists of attributes

A translation of the binary model of DICOM metadata into XML facilitates the discrete access to any attribute of the root ordered list, or of enclosed ones, thanks to the XML tool XPath.

Another translation of the binary model into JSON simplifies the parsing of subsets of metadata in QIDO responses using ecmascript (javascript) and the many other languages which support maps (also called associative array, or dictionary).

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntax. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginning and end tags, etc) by textual markup, which allows to replicate : 
- the association of multiple values to one key,
- the encapsulation of various items into one sequence,
- the nesting of the various attributes of a dataset into one items

These features imply that an attribute can not be correctly parsed without parsing the complete context preceeding it in order to discover its chain of encapsulation. This is really burdensome when the focus is merely to get or set one attribute in accordance to the object model defined in part 3 of the standard.

Our new representation aims at incorporating the context into a key part for the attribute, so that each attribute is fully defined individually by the key. 

We call this new representation **"DICOM Contextualized Key-Values"**.

The contextualizedKey-values representation can still be translated back and forth from and to the already existing binary, XML and JSON representations of DICOM datasets. It has been designed to easily serialize to anyone of the three others.


## implementation of the "ascending order" rule

In DICOM representations, the attributes shall be ordered in tag ascending order within the base dataset (and also within any encapsulated dataset). 

A tag in its binary form is a sequence of two two-bytes words (group and unit). The order of the bytes within the two-bytes words depends on the endianness of the computer. But as for now, big endian has been deprecated, and the canonical little endian binary representation of the tag in DICOM binary is a sequence of four bytes as follows:
- 0 group less significative byte (g)
- 1 group most significative byte (G)
- 2 unit less significative byte (u)
- 3 unit most significative byte (U)

Such serialization makes ordering tags difficult, because it implies permuting the byte order in each of the tags before ordering them. This is in fact what is performed in the text representation of a tag by means of a chain of 8 hexadecimal chars (two consecutive ones represent one byte) which respect the order GgUu, ready for ordering.

So our internal model of a tag is a chain of 4 bytes ordered GgUu.


## item-tag chain 

﻿### item-tag

A list of attributes is called an item.
A special attribute type sequence (SQ) contains a positional list of items (item 1 comes before item 2, which comes before item 3 and so on.
Recursion of sequence containment is authorized.
This implies that at each level of depth, an attribute is characterized by its item number followed by its tag.

### item-tag chain

When the attribute is buried into one or more levels of encapsulation of sequence, a chain of item-tags is required to locate it fully.

Although root tags in the dataset of a DICOM instance wouldn't need to be prefixed by an item number (there is none in the DICOM file), we we nonetheless create one. The idea is that the basic input for parsing isn't the instance but the series. So our itm number for root tags convey the instance number. 

All the instances of a series are registered within a unique LSM-Tree and diferenciated by the initial item number of the item-tag chain.
 
#### textual representation

Numbering is written in a byte chain of hexadecimals prefixed by padding zeros so that it is always represented with eight characters. For readability, a "_" (underscore) joins the rank prefix to the tag. 

For example, the item_tag chain 00000001_aaaaaaaa.00000002_bbbbbbbb refers to the attribute tagged bbbbbbbb of the second item of the root sequence attribute tagged aaaaaaaa of the dataset of the first instance within the LSM-Tree database.

#### binary representation

A four byte chain is used for that. In relation to the textual representation, two adjacent hexadecimals are perfectly represented by one byte.

## vr suffix

We add a two byte suffix to the item-tag chain, in order to precise de datatype of the value.

In the textual representation of the key, a "-" (hyphen) joins the item-tag chain with the the two capitalized letters of the VR. In the binary one, there is just two ascii bytes at the end of the byte chain.

### Sequences and items delimitations

With the purpose of simplifying the serialization into binary DICOM, we also materialize each item start, item end and sequence end of the dataset as if they were attributes. To make it possible, we created 3 private vr.
- item start tag: [item  ]_00000000-IQ
- item end tag  : [item  ]_FFFEE00D-IZ
- SQ end        : FFFEE0DD_00000000-SZ


Example: Sequence with an empty item (represented with a 00000000 tag) and an item with contents :
   * 00000001_aaaaaaaa-SQ
   * 00000001_aaaaaaaa.00000001_00000000-IQ
   * 00000001_aaaaaaaa.00000001_FFFEE00D-IZ
   * 00000001_aaaaaaaa.00000002_00000000-IQ
   * 00000001_aaaaaaaa.00000002_bbbbbbbb-LO
   * 00000001_aaaaaaaa.00000002_FFFEE00D-IZ
   * 00000001_aaaaaaaa.FFFEE0DD_00000000-SZ


### Range selection

Within the key ordered list, range selection is apropriate to select DICOM objects. A specific range selection, the sharedPrefix one is very usefull for:
- groups (group 0002, group 0010, private groups (odds with the exception of 0001,0003,0005,0007,FFFF
- sequence contents (all the items). Also works for encapsulated sequences
- item contents 
- attributes, when the VR is unknown


## Value formats

Rocksdb stores the value as a byte chain. This is ideal for binary contents

The last two ascii bytes of the key inform about the value DICOM format.

We follow __[Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#table_F.2.3-1)__, with some improvements: 
- We represent PN as one string made of segments separated by ^ and = (like in the binary representation).
- IS and DS are numbers
- AT is represented in the string form, like the tag part of rank_tag.

<html><body>
<!--StartFragment-->
VR Name | Type | JSON Data Type
-- | -- | --
AE | Application Entity | String
AS | Age String | String
AT | Attribute Tag | String
CS | Code String | String
DA | Date | String
DS | Decimal String | Number or String                                                                             See note.
DT | Date Time | String
FL | Floating Point Single | Number
FD | Floating Point Double | Number
IS | Integer String | Number or String                                                                             See note.
LO | Long String | String
LT | Long Text | String
OB | Other Byte | Base64 encoded octet-stream
OD | Other Double | Base64 encoded octet-stream
OF | Other Float | Base64 encoded octet-stream
OL | Other Long | Base64 encoded octet-stream
OV | Other 64-bit Very Long | Base64 encoded octet-stream
OW | Other Word | Base64 encoded octet-stream
PN | Person Name | Object containing Person Name component groups as strings (see Section F.2.2)
SH | Short String | String
SL | Signed Long | Number
SQ | Sequence of Items | Array containing DICOM JSON Objects
SS | Signed Short | Number
ST | Short Text | String
SV | Signed 64-bit Very Long | Number or String                                                                             See Note.
TM | Time | String
UC | Unlimited Characters | String
UI | Unique Identifier (UID) | String
UL | Unsigned Long | Number
UN | Unknown | Base64 encoded octet-stream
UR | Universal Resource Identifier or Universal Resource Locator (URI/URL) | String
US | Unsigned Short | Number
UT | Unlimited Text | String
UV | Unsigned 64-bit Very Long | Number or String.                                                                             See Note.

<!--EndFragment-->
</body>
</html>VR Name
	

Type
	

JSON Data Type

AE
	

Application Entity
	

String

AS
	

Age String
	

String

AT
	

Attribute Tag
	

String

CS
	

Code String
	

String

DA
	

Date
	

String

DS
	

Decimal String
	

Number or String

See note.

DT
	

Date Time
	

String

FL
	

Floating Point Single
	

Number

FD
	

Floating Point Double
	

Number

IS
	

Integer String
	

Number or String

See note.

LO
	

Long String
	

String

LT
	

Long Text
	

String

OB
	

Other Byte
	

Base64 encoded octet-stream

OD
	

Other Double
	

Base64 encoded octet-stream

OF
	

Other Float
	

Base64 encoded octet-stream

OL
	

Other Long
	

Base64 encoded octet-stream

OV
	

Other 64-bit Very Long
	

Base64 encoded octet-stream

OW
	

Other Word
	

Base64 encoded octet-stream

PN
	

Person Name
	

Object containing Person Name component groups as strings (see [Section F.2.2](https://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_F.2.2))

SH
	

Short String
	

String

SL
	

Signed Long
	

Number

SQ
	

Sequence of Items
	

Array containing DICOM JSON Objects

SS
	

Signed Short
	

Number

ST
	

Short Text
	

String

SV
	

Signed 64-bit Very Long
	

Number or String

See Note.

TM
	

Time
	

String

UC
	

Unlimited Characters
	

String

UI
	

Unique Identifier (UID)
	

String

UL
	

Unsigned Long
	

Number

UN
	

Unknown
	

Base64 encoded octet-stream

UR
	

Universal Resource Identifier or Universal Resource Locator (URI/URL)
	

String

US
	

Unsigned Short
	

Number

UT
	

Unlimited Text
	

String

UV
	

Unsigned 64-bit Very Long
	

Number or String.

See Note.
