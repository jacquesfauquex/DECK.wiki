# Using JSON in XSLT 3.0

For long, it was difficult to parse JSON object from XSLT scripts, especially because there were no equivalent formal structure within XLST. Various mapping function were published. But none would fit all cases and be easy to use. It the source document was JSON its remained easier to use javascript. If the source document was in XML, then XSLT was generally a more powerful and elegant choice.

But all this changed with XSLT 3.0 and XPath 3.1.

## XSLT 3.0
"XSLT 3.0 also includes support for maps (a data structure consisting of key/value pairs, sometimes referred to in other programming languages as dictionaries, hashes, or associative arrays). This feature extends the data model, provides new syntax in XPath, and adds a number of new functions and operators" https://www.w3.org/TR/xslt-30/#whats-new-in-xslt3

 XSLT 3.0 includes:

- New XSLT native elements called <null/>, <boolean>, <number>, <string>, <array> and <map> (with perfect equivalence to JSON structures)
- key value pair consists now in the value object and attach to it an attribute named "key"
- one standard mapping JSON 2 XML conversion, and the corresponding function json-to-xml
- one schema for json https://www.w3.org/TR/xslt-30/#schema-for-json
- two standard stylesheet (linear and pretty print) converting XML to JSON https://www.w3.org/TR/xslt-30/#xml-to-json-stylesheet

### Example:

```
map {
    "book": map {
        "title": "Data on the Web",
        "year": 2000,
        "author": [
            map {
                "last": "Abiteboul",
                "first": "Serge"
            },
            map {
                "last": "Buneman",
                "first": "Peter"
            },
            map {
                "last": "Suciu",
                "first": "Dan"
            }
        ],
        "publisher": "Morgan Kaufmann Publishers",
        "price": 39.95
    }
}
```

## XPATH 3.1

### short-hand syntax to construct and lookup maps and arrays

- $weekdays("Sunday") returns the associated value of the key Sunday
- $b("book")("author")(1)("last") returns "Abiteboul" in the example above
- A SquareArrayConstructor consists of a comma-delimited set of argument expressions. It returns an array in which each member contains the value of the corresponding argument expression.
    - [ $x, local:items(), <tautology>It is what it is.</tautology> ] creates an array with three members: the value of $x, the result of evaluating the function call, and a tautology element.
- A CurlyArrayConstructor can use any expression to create its members. It evaluates its operand expression to obtain a sequence of items and creates an array with these items as members. Unlike a SquareArrayConstructor, a comma in a CurlyArrayConstructor is the comma operator, not a delimiter.
    - array { $x } creates an array with one member for each item in the sequence to which $x is bound.
- [ [1, 2, 3], [4, 5, 6]](2)(2) evaluates to 5.
- the lookup operator "?" may be used instead of parenthesis.
    - ?name is equivalent to .("name")
    - ?2 is equivalent to .(2)
    - map { "first" : "Jenna", "last" : "Scott" }?first evaluates to "Jenna"
    - [4, 5, 6]?2 evaluates to 5

### useful embedded functions on maps and arrays

https://www.w3.org/TR/xpath-functions-31/#maps-and-arrays