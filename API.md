# Table of contents
-  [`dictim.d2.compile`](#dictim.d2.compile)  - Namespace for compiling dictim to d2.
    -  [`d2`](#dictim.d2.compile/d2) - Converts dictim elements to a formatted d2 string.
-  [`dictim.d2.parse`](#dictim.d2.parse)  - Namespace for parsing d2 and returning dictim format.
    -  [`dictim`](#dictim.d2.parse/dictim) - Converts a d2 string to its dictim representation.
    -  [`num-parses`](#dictim.d2.parse/num-parses) - Implementation detail: exposed for testing purposes only.
    -  [`parses-d2`](#dictim.d2.parse/parses-d2) - Implementation detail: exposed for testing purposes only.
-  [`dictim.dot.compile`](#dictim.dot.compile)  - Namespace for compiling dictim to graphviz' dot.
    -  [`dot`](#dictim.dot.compile/dot) - Converts dictim elements to a (formatted) dot string.
-  [`dictim.flat`](#dictim.flat)  - Namespace for flattening and (re)building dictim.
    -  [`build`](#dictim.flat/build) - Builds a sequence of flat-dictim elements into dictim.
    -  [`flat`](#dictim.flat/flat) - Flattens dictim elements into flat-dictim format.
-  [`dictim.format`](#dictim.format)  - Namespace for formatting d2 output of dictim.
    -  [`fmt`](#dictim.format/fmt) - Formats a d2 string.
    -  [`fmt-json`](#dictim.format/fmt-json) - Formats a json string.
-  [`dictim.json`](#dictim.json)  - Namespace for converting dictim to/ from json.
    -  [`from-json`](#dictim.json/from-json) - Desrializes the json to dictim.
    -  [`to-json`](#dictim.json/to-json) - Serializes the dictim to json.
-  [`dictim.template`](#dictim.template)  - Namespace for handling dictim templates.
    -  [`add-styles`](#dictim.template/add-styles) - Walks the supplied dictim edn and decorates with attrs and top level directives.
    -  [`postwalk-dictim`](#dictim.template/postwalk-dictim) - Similar to clojure.walk/postwalk but for dictim.
    -  [`prewalk-dictim`](#dictim.template/prewalk-dictim) - Similar to clojure.walk/prewalk but for dictim.
    -  [`remove-styles`](#dictim.template/remove-styles) - removes all maps from the nested form.
    -  [`walk-dictim`](#dictim.template/walk-dictim) - Similar to clojure.walk/walk but refined for dictim.
-  [`dictim.tests`](#dictim.tests) 
    -  [`attrs`](#dictim.tests/attrs) - Returns the attrs of a dictim element.
    -  [`children`](#dictim.tests/children) - Returns the children elements of a dictim element.
    -  [`element-type`](#dictim.tests/element-type) - Returns the dictim element type as a string.
    -  [`key`](#dictim.tests/key) - Returns the key of a dictim element.
    -  [`keys`](#dictim.tests/keys) - returns the keys of a dictim element.
    -  [`label`](#dictim.tests/label) - Returns the label of a dictim element.
    -  [`set-attrs!`](#dictim.tests/set-attrs!) - Sets the attrs of a dictim element.
    -  [`set-label!`](#dictim.tests/set-label!) - Sets the attrs of a dictim element.
    -  [`test-elem`](#dictim.tests/test-elem) - Checks that that elem conforms to the tests.
    -  [`test-fn`](#dictim.tests/test-fn) - When passed a sequence of <test> <value> pairs, returns a 1-arity function that evaluates each test against the argument passed to the function and returns the value associated with the first true test.
    -  [`valid-test?`](#dictim.tests/valid-test?) - Returns true if a data-form test is valid.

-----
# <a name="dictim.d2.compile">dictim.d2.compile</a>


Namespace for compiling dictim to d2




## <a name="dictim.d2.compile/d2">`d2`</a><a name="dictim.d2.compile/d2"></a>
``` clojure

(d2 & elems)
```

Converts dictim elements to a formatted d2 string.
   Validates each element, throws an error if invalid.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/compile.cljc#L166-L175">Source</a></sub></p>

-----
# <a name="dictim.d2.parse">dictim.d2.parse</a>


Namespace for parsing d2 and returning dictim format.




## <a name="dictim.d2.parse/dictim">`dictim`</a><a name="dictim.d2.parse/dictim"></a>
``` clojure

(dictim
 d2
 &
 {:keys [key-fn label-fn flatten-lists? retain-empty-lines?],
  :or {key-fn identity, label-fn str/trim, flatten-lists? false, retain-empty-lines? false}})
```

Converts a d2 string to its dictim representation.
   Each dictim element returned's type is captured in the :tag key
   of the element's metadata.
   Three optional functions may be supplied:
     :key-fn             a modifier applied to each key.
     :label-fn           a modifier applied to each label.
     :flatten-lists?     if true, flattens lists where every element is a shape
                         with just a key, & no label or attrs.
     :retain-empty-lines?  If true, empty lines are retained in the dictim output.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L256-L374">Source</a></sub></p>

## <a name="dictim.d2.parse/num-parses">`num-parses`</a><a name="dictim.d2.parse/num-parses"></a>
``` clojure

(num-parses d2 & kvs)
```

Implementation detail: exposed for testing purposes only
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L244-L247">Source</a></sub></p>

## <a name="dictim.d2.parse/parses-d2">`parses-d2`</a><a name="dictim.d2.parse/parses-d2"></a>
``` clojure

(parses-d2 d2 & kvs)
```

Implementation detail: exposed for testing purposes only
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L236-L240">Source</a></sub></p>

-----
# <a name="dictim.dot.compile">dictim.dot.compile</a>


Namespace for compiling dictim to graphviz' dot




## <a name="dictim.dot.compile/dot">`dot`</a><a name="dictim.dot.compile/dot"></a>
``` clojure

(dot & elems)
```

Converts dictim elements to a (formatted) dot string.
   Validates each element, throws an error if invalid.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/dot/compile.cljc#L302-L317">Source</a></sub></p>

-----
# <a name="dictim.flat">dictim.flat</a>


Namespace for flattening and (re)building dictim.




## <a name="dictim.flat/build">`build`</a><a name="dictim.flat/build"></a>
``` clojure

(build flat-elems)
```

Builds a sequence of flat-dictim elements into dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/flat.cljc#L152-L163">Source</a></sub></p>

## <a name="dictim.flat/flat">`flat`</a><a name="dictim.flat/flat"></a>
``` clojure

(flat elems)
```

Flattens dictim elements into flat-dictim format.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/flat.cljc#L122-L131">Source</a></sub></p>

-----
# <a name="dictim.format">dictim.format</a>


Namespace for formatting d2 output of dictim.




## <a name="dictim.format/fmt">`fmt`</a><a name="dictim.format/fmt"></a>
``` clojure

(fmt d2s & {:keys [tab], :or {tab 2}})
```

Formats a d2 string. :tab is the width of one indentation step.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/format.cljc#L45-L66">Source</a></sub></p>

## <a name="dictim.format/fmt-json">`fmt-json`</a><a name="dictim.format/fmt-json"></a>
``` clojure

(fmt-json jss & {:keys [tab], :or {tab 2}})
```

Formats a json string. :tab is the width of one indentation step.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/format.cljc#L69-L86">Source</a></sub></p>

-----
# <a name="dictim.json">dictim.json</a>


Namespace for converting dictim to/ from json.




## <a name="dictim.json/from-json">`from-json`</a><a name="dictim.json/from-json"></a>
``` clojure

(from-json js & args)
```

Desrializes the json to dictim
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/json.cljc#L24-L31">Source</a></sub></p>

## <a name="dictim.json/to-json">`to-json`</a><a name="dictim.json/to-json"></a>
``` clojure

(to-json dictim & {:as opts})
```

Serializes the dictim to json.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/json.cljc#L11-L16">Source</a></sub></p>

-----
# <a name="dictim.template">dictim.template</a>


Namespace for handling dictim templates




## <a name="dictim.template/add-styles">`add-styles`</a><a name="dictim.template/add-styles"></a>
``` clojure

(add-styles dict template)
(add-styles dict template directives)
```

Walks the supplied dictim edn and decorates with attrs and top level directives.
   template can be either:
     - a function that takes an elem and returns the attrs to be added
       to the elem (or nil).
     - a sequence of test and attribute pairs to be applied if the test succeeds.
       A comparison test has the form [<comparator> <accessor> <value>] where:
       - <comparator> is a string, one of the `comparators` var's keys in
         this namespace.
       - <accessor> is a string, one of the `accessors` var's keys in this
         namespace. Accessors allow you to access values of a dictim element,
         for example its `key` or `label`.
       - <value> is the value to be tested against.
         Example simple test: `["=" "key" "node123"]`
       A regex matching test has the form ["matches" <accessor> <regex-string>] where:
       - <accessor> .. same as for comparison test
       - <regex-string> .. a string representation of a java.util.regex.Pattern
       A nested test nests comparison/ matching tests with `and` and `or` statements.
         Example nested test:
         `["and" ["=" "type" "ctr"] ["=" "key" "node123"]]`
       Attributes are supplied using standard dictim, e.g. `{:style.fill "red"}`
   directives is a map of attrs to be added at the top level e.g. `{"classes"...}`
   If there are directives in the original dict, the new directives will be merge over them.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L45-L89">Source</a></sub></p>

## <a name="dictim.template/postwalk-dictim">`postwalk-dictim`</a><a name="dictim.template/postwalk-dictim"></a>
``` clojure

(postwalk-dictim f element)
```

Similar to clojure.walk/postwalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L27-L30">Source</a></sub></p>

## <a name="dictim.template/prewalk-dictim">`prewalk-dictim`</a><a name="dictim.template/prewalk-dictim"></a>
``` clojure

(prewalk-dictim f element)
```

Similar to clojure.walk/prewalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L33-L36">Source</a></sub></p>

## <a name="dictim.template/remove-styles">`remove-styles`</a><a name="dictim.template/remove-styles"></a>
``` clojure

(remove-styles dict & {:keys [retain-vars?], :or {retain-vars? false}})
```

removes all maps from the nested form. i.e. attrs and directives.
   If retain-vars? is true, :vars/"vars" attributes will be retained in the dictim,
   since vars can be part of the 'data side' of a piece of dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L92-L110">Source</a></sub></p>

## <a name="dictim.template/walk-dictim">`walk-dictim`</a><a name="dictim.template/walk-dictim"></a>
``` clojure

(walk-dictim inner outer element)
```

Similar to clojure.walk/walk but refined for dictim. Only walks into
   children of elements.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L15-L24">Source</a></sub></p>

-----
# <a name="dictim.tests">dictim.tests</a>






## <a name="dictim.tests/attrs">`attrs`</a><a name="dictim.tests/attrs"></a>
``` clojure

(attrs elem)
```

Returns the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L46-L48">Source</a></sub></p>

## <a name="dictim.tests/children">`children`</a><a name="dictim.tests/children"></a>




Returns the children elements of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L52-L52">Source</a></sub></p>

## <a name="dictim.tests/element-type">`element-type`</a><a name="dictim.tests/element-type"></a>
``` clojure

(element-type elem)
```

Returns the dictim element type as a string. Either:
   shape, conn, conn-ref, ctr, attrs, quikshape, cmt, empty-lines, list, elements or nil
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L78-L82">Source</a></sub></p>

## <a name="dictim.tests/key">`key`</a><a name="dictim.tests/key"></a>




Returns the key of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L21-L21">Source</a></sub></p>

## <a name="dictim.tests/keys">`keys`</a><a name="dictim.tests/keys"></a>




returns the keys of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L63-L63">Source</a></sub></p>

## <a name="dictim.tests/label">`label`</a><a name="dictim.tests/label"></a>




Returns the label of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L32-L32">Source</a></sub></p>

## <a name="dictim.tests/set-attrs!">`set-attrs!`</a><a name="dictim.tests/set-attrs!"></a>




Sets the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L99-L101">Source</a></sub></p>

## <a name="dictim.tests/set-label!">`set-label!`</a><a name="dictim.tests/set-label!"></a>




Sets the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L118-L120">Source</a></sub></p>

## <a name="dictim.tests/test-elem">`test-elem`</a><a name="dictim.tests/test-elem"></a>
``` clojure

(test-elem tests elem)
```

Checks that that elem conforms to the tests.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L280-L284">Source</a></sub></p>

## <a name="dictim.tests/test-fn">`test-fn`</a><a name="dictim.tests/test-fn"></a>
``` clojure

(test-fn tests)
```

When passed a sequence of <test> <value> pairs, returns a 1-arity function
   that evaluates each test against the argument passed to the function and
   returns the value associated with the first true test. Either `:else` or `"else"`
   can be used in the second last position to create a catch all clause in the
   function returned.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L297-L306">Source</a></sub></p>

## <a name="dictim.tests/valid-test?">`valid-test?`</a><a name="dictim.tests/valid-test?"></a>
``` clojure

(valid-test? t)
```

Returns true if a data-form test is valid. A test may be simple, i.e. in the form
   [<comparator> <accessor> <value>] e.g. ["=" "key" "Steve"]
   or use the "and" "or" keywords to arbitrarily nest simple tests. e.g.
   ["and" ["=" "element-type" "shape"]
             ["or" ["=" "key" "app14181"] ["=" "key" "app14027"]]]
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L193-L200">Source</a></sub></p>
