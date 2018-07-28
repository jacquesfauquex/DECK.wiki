# DICOM APath
Ordered keypath-value representation of DICOM instances for big data and machine learning

## Background

DICOM binary metadata format improves the basic key/value paradigma in three axis:

* the attributes are orderered within lists in function of 4-byte tags identifying each attribute.
* an attribute can be multivalued,
* an attribute can be the root of an array of enclosed ordered lists of attributes

A translation of the binary model to XML facilitated the discrete access to any attribute of the root ordered list, or of enclosed ones, thanks to XPath. The XML schema also introduced an alternative indexing by means of keywords, which are not ordered alphabetically within the ordered list.

Another translation of the binary model to JSON simplified the parsing of subsets of metadata in QIDO responses using ecmascript (javascript) and the many other languages which support maps objects (also called associative array, or dictionary).

Both the XML and JSON traductions are text-based representations derived from the explicit binary syntax. They replace the binary structuring glue (prefix, signature, group length, value length, paddings, item and sequence beginnning and end tags, etc) by textual markup.

Data typing is also simplified with the use of generic text-based types: UTF-8 string, base64 ascii string and number, instead of the gran variety of DICOM binary data types. The original datatype name is written as a property of the attribute in order to facilitate backward translation to the binary representation. This is why we stated earlier that XML and JSON traducciones are derives from the explicit binary syntax.

No doubt these new representations were great improvement for human readability and use over the web.

But on the other hand, text tags and keywords, text markup, the additional layer of JSON object description and generic datatypes are counter productive for big data and machine learning tasks, which are performed orders of magnitude faster on size- and indexation- optimized flat key-value ordered lists.

With big data and machine learning in mind, and also pacs, we postulate the creation of a new representation which represents the DICOM instance as an ordered flat list of key-value pairs. We call it "APath" (Attribute Path). The asonance of "APath" with "XPath" is on purpose.

The APath representation can be translated  back and forth from and to binary, XML and JSON representations.

## Tags in ascending order
In DICOM representations, the attributes shall be ordered in ascending order. This rule is currently originating some benefits:

* group 2 comes first,
* text encoding is defined before any other attributes in the dataset,
* from a specific location in the stream, a parser knows if another tag is to be found before the current one or after it,
* pixels come last.

All of these benefits are associated exclusively to attributes of the root ordered list. We found it to be too little benefits.  

We believe that the requirement of ordered list is excelent for fast discreet access to attributes or range of attributes, which is a pre-condition for efficient big data work. We just need to define the representation which makes better use of this rule.

APath (=AttributePath), of which the fundamental variant it the "ascii tag-path", is designed with this objective as its main motivation.

### ascii tag-path 
An ascii tag-path is represented as follows:

* Encapsulated attributes are treated in accordance to the DICOM QIDO-RS filter format, which defines aaaaaaaa.bbbbbbbb as the attribute designed by tag `bbbbbbbb` included in the (first) item of sequence designed by tag aaaaaaaa;
* aaaaaaaa.bbbbbbbb represents the complex concept of the attribute, but not its place within an item or a list of values. We append the latter information with a "$" (dollar) after the conceptual part. For instance aaaaaaaa.bbbbbbbb$2.1 means the first value of attribute `bbbbbbbb` of item 2 of the sequence `aaaaaaaa`;
* If the attribute contains a numeric array, we do not repeat the complete tagpath for each of the items of the array. Instead we use one tagpath terminated by a dot instead of the index of the value.  For instance aaaaaaaa.bbbbbbbb$2.. means all the values of attribute `bbbbbbbb` of item 2 of the sequence `aaaaaaaa`;
* In many cases the sequence contains a unique item containing a monovalued attribute. In theses cases, the appendix may be omitted. For instance `aaaaaaaa.bbbbbbbb` equals `aaaaaaaa.bbbbbbbb$1.1`;
* The data type may be appended with a "~" (tilde). The information relative to the datatype comes last, after the conceptual part and the eventual positional part. This appendix is optional, unless:

    * the attribute is an empty sequence,
    * the attribute is an empty item,
    * the attribute in the dictionary DICOM supports more than one data type,
    * the attribute is not present in the dictionary DICOM.

* The sequence start tag only appears a a placeholder for empty sequence. Else it doesn't appear. It is represented with a zero in the positional part, a datatype "SQ" and a corresponding null value. For instance, aaaaaaaa$0~SQ . This markup is necessary in order to register an empty sequence type 2.
* In the same way, an empty item start tag is represented with its item number in the positional part, followed by the datatype "SQ" and corresponding null value. For instance, aaaaaaaa$1~SQ (1 being the number of the item).

### some reflexions on the ASCII tag-path 
The URL safe and URL sub-delim characters used mean that a tag-path can be used within an URL.

The ASCII value of the separators, together with the alphanumeric segments, make sure that when a binary or ASCII clasification occurs, the primary conceptual and secundary positional orders are respected both at the same time.

When the path is written in ASCII, it is possible to substitute the tags by the corresponding keywords, to make the path more legible (second variant of the APath). Doing so, the path gets much larger and less adequate for searching functions. But it is perfectly reasonable to leave the choice to the user, and then on the server side, to translate keywords into tags in order to beneficiate from searches on ordered tag-path lists.

### ascii tag-path range
The tag-path range is the primitive way to use tag-paths in filters.

* "-" (hyphen) articulates the lower and upper boundaries of a range of tag-paths.
* ".+" (dot plus) at the end of the conceptual part of an upper boundary limit pushes the limit up to the highest descendent the upper boundary. For instance `-aaaaaaaa.+` is an upper boundary which will include `aaaaaaaa.bbbbbbbb`
* When there is nothing after the hyphen or no hyphen at all, the parser creates an implicit upper bound equal to the lower one followed by ".+"

`00100010` is equal to `00100010.+` This include every posible tag-path pointing to the patient name

    * 00100010 (concept)
    * 00100010$1 (concept+position)
    * 00100010$1~PN (concept+position+datatype)
    * 00100010~PN (concept+datatype)

* ".+" alone means a range including all tag-paths of the dataset.

It is worth observing that this syntaxis is regex-friendly. All but the dot are normal characters. Dot represents any character but is always in the same position in any tag-path. Dot plus captures everything until a "$" or a "~" appears in the string.

### Binary APath
The same tag path can be represented in a savvy binary variant as a byte string.

* Simple tag-path are represented by a multiple of 4 bytes. For instance, 00101002.00100020 would be represented by the byte string 0x00 0x10 0x10 0x02 0x00 0x10 0x00 0x20.
* In case the tag path also contains a positional part, we append a byte 0xFF and then the positional part as a multiple of 4 bytes, Each of the groups of 4 bytes correspond to the same group in the conceptual part and are written as big endian 4 bytes unsigned integer, that is with the most significative bytes first.
* If the JSON format ends with the datatype, the binary one ends also with the two bytes corresponding to the datatype.

This binary representation allows clasification performed on the whole string of bytes from left to right without the need to pay attention to what belongs to the conceptual part, positional part or datatype one. There is also no need to invert the order of any group of bytes. We discovered that this type of representation is called trie in computer science ( https://en.wikipedia.org/wiki/Trie ).

Moreover, the binary format contains indication of if it contains positional information or data type information thanks to the length of the tag-path.

* modulus 0 indicates that it is purely conceptual
* modulus 1 indicates that half of it is conceptual and half of it is positional (with a 0xFF inbetween)
* modulus 2 indicates that it is conceptual and ends with two bytes informing of the data type
* modulus 3 indicates that it ends with two bytes informing of the data type and is made of two parts separated by FF for the conceptual and positional information in the tag-path.

## Values
value formats follow Table F.2.3-1. DICOM VR to JSON Data Type Mapping of the DICOM standard, with one exception: PN, which components are represented in only one string made of segments separated by ^ and =.

## API REST and backend server
APath representation optimized for big data is specified as a generic API made of commands REST and JSON objects which can easily drive key-value databases. It should be possible to use other types of datastore backends, but it is supposed that performance would be orders of magnitude faster when the backend is an ordered key-value database.[[Key-Value databases]](https://github.com/jacquesfauquex/APath/wiki/Key-value-databases)

For sure, HTTP methods GET, DELETE and PUT shall be provided to mimic key-value database operations on atributes.

But we will also define a method POST for scripts building higher level functions using the atomic GET, DELETE and PUT operations on the server side. 

### GET
HTTP GET is the basis for actual WADO-RS and QIDO-RS.

* RetrieveStudy, RetrieveSeries, RetrieveInstance,RetrieveFrame, 
* RetrieveBulkdata, 
* RetrieveStudyMetadata, RetrieveSeriesMetadata, RetrieveInstanceMetadata, 
* RetrieveStudyRendered, RetrieveSeriesRendered, RetrieveInstanceRendered, RetrieveFramesRendered,
* SearchForStudies, SearchForSeries, SearchForInstances

The new GET extends the current QIDO-RS functionality on returned attributes. With the new functionality, it is posible to return a list of attributes limited to the ones specified in the request. The new GET is called with the suffix "/attributes" appened to the corresponding QIDO-RS path:

* <SERVICE>/studies/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/series/attributes?
* <SERVICE>/series/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/instances/attributes?
* <SERVICE>/instances/attributes?

The response is always a JSON object (Media Type "application/json"). The "Accept" parameter is not necessary in the headers of the request and not taken into account for the response.

All the parameters are as in QIDO-RS, except for "includefield" which is not allowed. One or two parameters replace it:
- "list=" followed by one or more APaths or APath ranges separated with a coma
- "module=" followed by one or more module name, "QIDO-RS", "private"

A same APath may be repeated once in the list and once in one or more modules. 

When no object matching the search filters is found, the response has a status 204 and no body. When objects matching the search filters are found, the response has a status 200 and is made of a unique json object.

### GET response body
The JSON response object is an object made of:

- req, which repeats the request url invoked witout the offset and limit parameters
- resp indicates the range of matches returned, the total count of matches and the request uri for the next page.
- data contains the data of the matches
- dict contains vr, keyword and eventually other information on the tags used within the data

data in turn contains two or more parallel arrays. Same index items in these arrays correspond to a same dicom object. The array uids is the reference of the object by means of its uids. If it is a study, this is the StudyInstanceUID. If it is a series, this is a composition of StudyInstanceUID and SeriesInstanceUID. If it is a SOP instance, this is a composition of StudyInstanceUID, SeriesInstanceUID and SOPInstanceUID. Data second and following array(s) is(are) either  an array called list (corresponding to parameter list) or an array called moduleX (corresponding to one item of the parameter module). These array "list" or "moduleX" contain one JSON object for each of the DICOM objetcs in the response. The JSON object is made of two parallel arrays called apath and value which list the attributes and their corresponding values.

The values can be:

- string
- number
- array (in the case of attributes with list of numeric values)
- null (in the case of attribute without value)
- object (in the case of BulkdataURI)

```
{
    "req":  {
        "uri": "http://",
        "date": isodate
    },
    "resp": {
        "offset": 1,
        "limit": 20,
        "count": 100,
        "next": "http://",
        "date": isoDate
    },
    "data": {
        "uids": [
            "studyUID_seriesUID_instanceUID"
        ],
        "list": [
            {
                "apath": [
                    "aaaaaaaa.bbbbbbbb",
                    "cccccccc$.~FD",
                    "dddddddd",
                    "eeeeeeee"
                ],
                "value": [
                    "X^Y",
                    [ 6.5454 , 6.4343 ],
                    null,
                    {"bulkdataURI": "http://"}
                ]
            }
        ],
        "module1": [
            {
                "apath": [],
                "value": []
            }
        ]
    },
    "dict": {
        "tag": ["00100010"],
        "vr": ["PN"],
        "key": ["PatientName"]
    }
}
```

### HEAD
Has the same behaviour as GET and also the same response status 200 or 204, but as far as 200 is concerned, the body is not appened to the response. Instead a parameter "X-total-count" is added to the header and contains the total count of items filtered.

### DELETE
The request has the same syntax as the GET, except for the verb DELETE.

If the action was successful, the methods returns a status 204 and no body.

### PUT
The request is similar to the GET, except for the verb PUT. There is no parameter, but a body which adopts the same formats as the body of the response to the GET.

The answer is a 201 if there were no instance with the SOPInstanceUID or a 204.

### POST
The command GET, HEAD, DELETE and PUT on DICOM attributes get all the more interesting when combined together with conditional and loop logics. If this process is performed on the server side before returning a unique response to the client, everything is faster and safer (less information passes through the web). So we use POST to send a script from the client to the server for execution before receiving a unique response with the data generated by the execution of the script. [[POST ecmascript]](https://github.com/jacquesfauquex/APath/wiki/POST-ecmascript)

This command is called with the suffix /script appened to the context of application and support QIDO-RS query parameters only.

* <SERVICE>/studies/script?
* <SERVICE>/studies/{StudyInstanceUID}/series/script?
* <SERVICE>/series/script?
* <SERVICE>/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/script?
* <SERVICE>/studies/{StudyInstanceUID}/instances/script?
* <SERVICE>/instances/script?

A carefull implementation of this service would obviously integrate a PEP (Policy Enforcement Point) or WAF (Web Application Firewall) as first responder before real processing is performed. The context limited to a study or a series, or an instance would be a criteria for the evaluation of the authorization. The commands GET, HEAD, DELETE and PUT inside the ecmascript would not be authorized to reach any resource not authorized by the context and the QIDO-RS query filter attached to it.

The media type of the POST is "application/ecmascript"

The "Accept" parameter of the request defines the media-type of the response.