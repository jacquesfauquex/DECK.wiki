We study the capabilities of Path 3.1 and XSLT 3.0 in reference to the structure of a JSON response to GET, in order to check if the structure returned is easily dealt with using this language.

The election of XPath 3.1 and XSLT 3.0 as an example is somewhat arbitrary, but also may make sense. XPATH and XSLT have always been excellent to deal elegantly with trees and complex structures and now XPath 3.1 and XSLT 3.0 can be run as javascript [[see]](https://github.com/jacquesfauquex/APath/wiki/XSLT-within-JAVASCRIPT).

# Array with XPATH 3.1 and JSON with XSLT 3.0

## XPath 3.1 introduces arrays as a new data type, different from sequences:
 
- An array is a single item ($array[1] returns the entire array).
- Arrays can be nested.
- An array acts as a function from integer positions to associated values, so the function call $array($index) can be used to retrieve the array member at a given position. The function corresponding to the array has the signature 
```
function($index as xs:integer) as item()*
```
- The fact that an array is a function item allows it to be passed as an argument to higher-order functions that expect a function item as one of their arguments.

- A SquareArrayConstructor consists of a comma-delimited set of argument expressions. It returns an array in which each member contains the value of the corresponding argument expression. 
```
[ $x, local:items(), <tautology>It is what it is.</tautology> ]
```
creates an array with three members: the value of $x, the result of evaluating the function call, and a tautology element.
- A CurlyArrayConstructor can use any expression to create its members. It evaluates its operand expression to obtain a sequence of items and creates an array with these items as members. Unlike a SquareArrayConstructor, a comma in a CurlyArrayConstructor is the comma operator, not a delimiter.
```
array { $x }
```
creates an array with one member for each item in the sequence to which $x is bound.

### functions on arrays
https://www.w3.org/TR/xpath-functions-31/#maps-and-arrays

```
array:size	      Returns the number of members in the supplied array.
array:get	      Returns the value at the specified position in the supplied
                      array (counting from 1).
array:put	      Returns an array containing all the members of a supplied
                      array, except for one member which is replaced with a new
                      value.
array:append	      Returns an array containing all the members of a supplied 
                      array, plus one additional member at the end.
array:subarray	      Returns an array containing all members from a supplied 
                      array starting at a supplied position, up to a specified
                      length.
array:remove	      Returns an array containing all the members of the supplied
                      array, except for the members at specified positions.
array:insert-before   Returns an array containing all the members of the supplied
                      array, with one additional member at a specified position.
array:head	      Returns the first member of an array, that is $array(1).
array:tail	      Returns an array containing all members except the first
                      from a supplied array.
array:reverse	      Returns an array containing all the members of a supplied
                      array, but in reverse order.
array:join	      Concatenates the contents of several arrays into a single
                      array.
array:for-each	      Returns an array whose size is the same as
                      array:size($array), in which each member is computed by
                      applying $function to the corresponding member of $array.
array:filter	      Returns an array containing those members of the $array
                      for which $function returns true.
array:fold-left	      Evaluates the supplied function cumulatively on 
                      successive members of the supplied array.
array:fold-right      Evaluates the supplied function cumulatively on
                      successive values of the supplied array.
array:for-each-pair   Returns an array obtained by evaluating the supplied
                      function once for each pair of members at the same position
                      in the two supplied arrays.
array:sort	      Returns an array containing all the members of the supplied
                      array, sorted according to the value of a sort key supplied
                      as a function.
array:flatten	      Replaces any array appearing in a supplied sequence with
                      the members of the array, recursively.
```

### Evaluation of XPATH 3.1 array
This functionality is very well suited to exploration and modification of Ordered Key-Value databases:

- being a consecutive integer indexed ordered list, it preserves the possibility to work on ranges
- being a function that can be repeated and nested within complex statements, array can be used inside one-liner selects which work on complex articulation of Ordered Key-Value databases.
- B-tree search can be specifically tuned thanks to carefully crafted recursive higher order functions. That is, with this higher order functions, arrays can be inspected as if they were maps.

Let's say we manage two parallel arrays, one with keys and the other with values at corresponding indexes. Then a higher order function can find the index of a specific key to be used to retrieve the corresponding value in the other array. This is more work than using a map (which just does that under the hood), but this is largely compensated by the possibility of fine-grain tuning of each of the steps. 

## Using JSON with XSLT 3.0
https://www.w3.org/TR/xslt-30/#whats-new-in-xslt3

"XSLT 3.0 supports maps (a data structure consisting of key/value pairs, sometimes referred to in other programming languages as dictionaries, hashes, or associative arrays) and all the other structures of JSON:
```
<null/>
<boolean>
<number>
<string>
<array>
<map>
```
keys are represented by the attribute of the same name. Example:
```
<?xml version="1.1" encoding="UTF-8"?>
<map>
    <map key="dataset">
        <array key="00000001-00080002_CS">
            <string>MUNDO</string>
            <string>LINDO</string>
        </array>
        <string key="00000001-00080005_CS">ISO_IR 100</string>
        <array key="00000001-0008103E_PN">
            <string>a^^^^=a</string>
            <string>a^b^c^d^e==^^^^e</string>
            <string>a^^c=a^^^d=a^^^^e</string>
        </array>
        <string key="00000001-0020000E_UI">2.25.122801937713916620771692490997587045049</string>
        <number key="00000001-00200011_SL">-16</number>
        <boolean key="00000001-00080000_SQ">true</boolean>        
        <null key="00000001-00080000.00000001-00000000_IQ"/>
        <null key="00000001-00080000.00000001-FFFEE00D_IZ"/>
        <null key="00000001-00080000.00000002-00000000_IQ"/>
        <boolean key="00000001-00080000.00000002-0000000E_SQ">true</boolean>        
        <null key="00000001-00080000.00000002-0000000E.00000001-00000000_IQ"/>
        <string key="00000001-00080000.00000002-0000000E.00000001-00000001_CS">HOLA</string>
        <null key="00000001-00080000.00000002-0000000E.00000001-FFFEE00D_IZ"/>
        <null key="00000001-00080000.00000002-FFFEE00D_IZ"/>
        <boolean key="00000001-00080000.00000002-FFFEE0DD_SZ">false</boolean>
        <boolean key="00000001-FFFEE0DD_SZ">false</boolean>
    </map>
</map>
```
XSLT 3.0 also includes:
- one standard mapping JSON 2 XML conversion, and the corresponding function json-to-xml
- one schema for json https://www.w3.org/TR/xslt-30/#schema-for-json
- two standard stylesheet (linear and pretty print) converting XML to JSON https://www.w3.org/TR/xslt-30/#xml-to-json-stylesheet

## XSLT 3.0 map
[Definition: A map is a function that associates a set of keys with values, resulting in a collection of key / value pairs.] [Definition: Each key / value pair in a map is called an entry.] [Definition: The value associated with a given key is called the associated value of the key.]

Since map is also a function: Invoking the map as a function item has the same effect as calling get: that is, when $map is a map, the expression $map($K) is equivalent to map:get($map, $K). Similarly, the expression map:get(map:get(map:get($map, 'employee'), 'name'), 'first') can be written as $map('employee')('name')('first').

Moreover, being functions maps may be used inside Higher-Order functions.

### functions on maps
https://www.w3.org/TR/xpath-functions-31/#map-functions

```
op:same-key	Determines whether two atomic values can coexist as separate keys
                within a map.
map:merge	Returns a map that combines the entries from a number of existing
                maps.
map:size	Returns the number of entries in the supplied map.
map:keys	Returns a sequence containing all the keys present in a map
map:contains	Tests whether a supplied map contains an entry for a given key
map:get	        Returns the value associated with a supplied key in a given map.
map:find	Searches the supplied input sequence and any contained maps and
                arrays for a map entry with the supplied key, and returns the
                corresponding values.
map:put	        Returns a map containing all the contents of the supplied map,
                but with an additional entry, which replaces any existing entry
                for the same key.
map:entry	Returns a map that contains a single entry (a key-value pair).
map:remove	Returns a map containing all the entries from a supplied map,
                except those having a specified key.
map:for-each	Applies a supplied function to every entry in a map, returning
                the concatenation of the results.
```

## Higher-Order Functions
https://www.w3.org/TR/xpath-functions-31/#higher-order-functions

Functions that accept functions among their arguments, or that return functions in their result, are described in this specification as higher-order functions.

```
fn:for-each	  Applies the function item $action to every item from the 
                  sequence $seq in turn, returning the
                  concatenation of the resulting sequences in order.
fn:filter	  Returns those items from the sequence $seq for which the
                  supplied function $f returns true.
fn:fold-left	  Processes the supplied sequence from left to right,
                  applying the supplied function repeatedly to each item in 
                  turn, together with an accumulated result value.
fn:fold-right	  Processes the supplied sequence from right to left, applying
                  the supplied function repeatedly to each item in turn,
                  together with an accumulated result value.
fn:for-each-pair  Applies the function item $action to successive pairs of items
                  taken one from $seq1 and one from $seq2, returning the 
                  concatenation of the resulting sequences in order.
fn:sort	          Sorts a supplied sequence, based on the value of a sort key
                  supplied as a function.
fn:apply	  Makes a dynamic call on a function with an argument list
                  supplied in the form of an array.
```

### Regex on strings
https://www.w3.org/TR/xpath-functions-31/#string.match

```
fn:matches	   Returns true if the supplied string matches a given regular
                   expression.
fn:replace	   Returns a string produced from the input string by replacing
                   any substrings that match a given
                   regular expression with a supplied replacement string.
fn:tokenize	   Returns a sequence of strings constructed by splitting the
                   input wherever a separator is found; the separator is any 
                   substring that matches a given regular expression.
fn:analyze-string  Analyzes a string using a regular expression, returning an
                   XML structure that identifies which parts of the input
                   string matched or failed to match the regular expression,
                   and in the case of matched substrings, which substrings 
                   matched each capturing group in the regular expression.
```

### Base64
https://www.w3.org/TR/xpath-functions-31/#binary-functions

```
op:base64Binary-equal	      Returns true if two xs:base64Binary values 
                              contain the same octet sequence.
op:base64Binary-less-than     Returns true if the first argument is less 
                              than the second.
op:base64Binary-greater-than  Returns true if the first argument is greater
                              than the second.
```

## Snippets of notation and functions relative to APath
...to be continued...