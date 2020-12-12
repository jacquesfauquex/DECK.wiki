# APath JSON REST API
APath representation optimized for big data is specified as a generic API made of commands REST con JSON objects which can easily drive key-value databases. It should be possible to use other types of datastore backends, but it is supposed that performance would be orders of magnitude faster when the backend is an ordered key-value database.[[Key-Value databases]](https://github.com/jacquesfauquex/APath/wiki/Key-value-databases)

HTTP methods GET and HEAD are provided to communicate with the key-value database. We also define a method POST for higher level functions scripts composing atomic GET and HEAD functions to be executed on the server. 

### GET
HTTP GET is the basis for actual WADO-RS and QIDO-RS command:

* RetrieveStudy, RetrieveSeries, RetrieveInstance,RetrieveFrame, 
* RetrieveBulkdata, 
* RetrieveStudyMetadata, RetrieveSeriesMetadata, RetrieveInstanceMetadata, 
* RetrieveStudyRendered, RetrieveSeriesRendered, RetrieveInstanceRendered, RetrieveFramesRendered,
* SearchForStudies, SearchForSeries, SearchForInstances

The new GET extends the current QIDO-RS functionality on returned attributes. With the new functionality, it is posible to return a list of attributes limited to the ones specified in the request (can be cero or more, a module, or even a complete instance as in a WADO command). The new GET is called with the suffix "/attributes" appened to the corresponding QIDO-RS path:

* <SERVICE>/studies/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/series/attributes?
* <SERVICE>/series/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/attributes?
* <SERVICE>/studies/{StudyInstanceUID}/instances/attributes?
* <SERVICE>/instances/attributes?

The "Accept" parameter is not necessary in the headers of the request and not taken into account for the response, which is always Media Type "application/json".

All the parameters are as in QIDO-RS, except for "includefield" which is not allowed. One or two parameters replace it, eventually:
- "list=" followed by one or more APaths or APath ranges separated with a coma
- "module=" followed by the name of one or more modules, "QIDO-RS", "private", ...

To the parameters "offset" and "limit", we add a parameter "orderby", which accepts an unique Path.

A parameter "dict", which value should be "true", allows to switch on the presence of the "dict" object in the answer. 

The response includes:
- a status 204 when no object matching the search filters is found, or 200 in the other case
- a parameter "X-total-count" in the header which contains the total count of items filtered.
- a body made of a unique json object.

### GET response body
The JSON response object is an object made of:

- req, which repeats the request url invoked witout the offset and limit parameters
- resp indicates the range of matches returned, the total count of matches and the request uri for the next page.
- data contains the data of the matches
- dict contains vr, keyword and eventually other information (module, etc) corresponding to the tag paths used within the data

data in turn contains two or more parallel arrays. Same index items in these arrays correspond to a same dicom object. The array uids is the reference of the object by means of its uids. If the objects of the response are studies, the array will contain StudyInstanceUIDs.  If the objects of the response are series,  the array will contain a composition of StudyInstanceUID and SeriesInstanceUID. If the objects of the response are SOP instances, the array will contain a composition of StudyInstanceUID, SeriesInstanceUID and SOPInstanceUID.
Data second and following parallel array(s) is(are) either an array called list (corresponding to parameter list or arrays called moduleX, moduleY, ... (corresponding to one item of the parameter module). These arrays list or moduleX, moduleY, ... contain one JSON object for each of the DICOM objetcs in the response. The JSON object is made of two parallel arrays called apath and value which list the attributes and their corresponding values.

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
                    "cccccccc#.~FD",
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
    },
    "err": {
        "client": "",
        "server": ""
    }
}
```

### HEAD
Has the same behaviour as GET and also the same response status 200 or 204, but the body is not appened to the response.

### POST
Sometimes one needs to combine various GET together with conditional and loop logics. If this process is performed on the server side before returning a unique response to the client, everything is faster and safer (less information passes through the web). So we use POST to send a script from the client to the server for execution before receiving an unique response with the data generated by the execution of the script. [[POST ecmascript]](https://github.com/jacquesfauquex/APath/wiki/POST-ecmascript)

This command is called with the suffix /script instead of /attributes.

* <SERVICE>/studies/script?
* <SERVICE>/studies/{StudyInstanceUID}/series/script?
* <SERVICE>/series/script?
* <SERVICE>/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/script?
* <SERVICE>/studies/{StudyInstanceUID}/instances/script?
* <SERVICE>/instances/script?

It supports QIDO-RS query parameters ( except for "includefield"). These parameters define the scope allowed for commands inside the script. No "list" or "module" query parameter is accepted, since these will be present in the script itself.

A carefull implementation of this service would obviously integrate a PEP (Policy Enforcement Point) or WAF (Web Application Firewall) as first responder before real processing is performed. The context limited to a study or a series, or an instance would be a criteria for the evaluation of the authorization. The commands GET and HEAD inside the ecmascript would not be authorized to reach any resource not authorized by the context and the QIDO-RS query filter attached to it.

The media type of the POST is "application/ecmascript"

The "Accept" parameter of the request defines the media-type of the response. When "Accept" is not specified, application/json is the default media-type of the response and returns the data in the format of the GET response.

But the server may accept other media-types in the "Accept" parameter. For instance, it may return a text/xml a application/dicom+json, a text/html or whatever type the script is able to create.

## COMUNICATION  USE CASES solved with APath

* **discrete access to any attribute of any instance** -> APath syntaxis
* **access to DICOM modules** -> predefined modules in the request
* **versatility of the inclusion of the request in heterogeneous development platform** -> HTTP GET URI format without headers nor body
* **easy parsing of the response**  -> one unique json object for responses with attributes found, with no attributes found, or with error
* **potentially huge response** -> paging from equipotent source using offset and limit like in qido, but adding also count of the total filtered entries.
* **posibility to continue an aborted loop of requests of page from where it stopped** -> the information in the object resp makes posible an audit of which pages were downloaded and which ones are lacking.
* **possibility to aggregate the responses of various servers to the same request into one ordered set**