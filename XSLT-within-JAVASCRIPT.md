# XSLT within JAVASCRIPT

For long, XSLT 1.0 has been available in most browsers. But XSLT 2.0 never made its way through.

Meanwhile javascript become more powerful and faster, with excellent implementations in all the main browsers.

Fortunately, Thanks to Saxonica and Michael Kay, XSLT 3.0 is making its way to the browsers now by way of xslt compiled code interpreted by javascript.

JSON (fundamental representation of objects in javascript) is a data model much more restricted than the one of xml. https://www.saxonica.com/papers/xmlprague-2016mhk.pdf evaluates in parallel two options:

- json-to-xml and xml-to-json can be used as the first and last step of complex transformations which make use of the ancestor axis and sibling axis (concepts which don't exist in JSON data model).
- JSON maps and arrays management without use of a corresponding xml structure.

http://www.saxonica.com/papers/xmlprague-2018mhk.pdf is recommended reading in order to design and evaluate the APath results representation.

(to be continued)

## saxon-js
https://www.balisage.net/Proceedings/vol17/html/Lockett01/BalisageVol17-Lockett01.html

http://www.saxonica.com/saxon-js/documentation/index.html#!development/http

https://www.saxonica.com/papers/xmllondon-2017ond.pdf

### saxon-js XForms

http://www.saxonica.com/papers/xmlprague-2018ond.pdf

https://github.com/Saxonica/Saxon-Forms

### saxon-js node.js
https://stackoverflow.com/questions/50984147/saxonjs-on-node-js

Michael Kay:

"I'm afraid the documentation was somewhat jumping the gun. We do have users who have reported getting the code to run under Node.js, and we have done it ourselves "in the lab", but it requires source code tweaks to the issued product. As released, the code runs under two platforms, the browser platform and Nashorn (and under Nashorn, it assumes our test harness which is not released).

We're working on a version for Node.js. Doing this properly as a product needs a lot of functionality that isn't in the browser version, for example in XML parsing and serialization, debugging support, command line interfaces and APIs, etc."