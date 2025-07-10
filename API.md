# Table of contents
-  [`dictim.d2.compile`](#dictim.d2.compile)  - Namespace for compiling dictim to d2.
    -  [`d2`](#dictim.d2.compile/d2) - Converts dictim elements to a formatted d2 string.
    -  [`opts`](#dictim.d2.compile/opts)
-  [`dictim.d2.parse`](#dictim.d2.parse)  - Namespace for parsing d2 and returning dictim format.
    -  [`dictim`](#dictim.d2.parse/dictim) - Converts a d2 string to its dictim representation.
    -  [`label-regex`](#dictim.d2.parse/label-regex)
    -  [`num-parses`](#dictim.d2.parse/num-parses) - Implementation detail: exposed for testing purposes only.
    -  [`parses-d2`](#dictim.d2.parse/parses-d2) - Implementation detail: exposed for testing purposes only.
-  [`dictim.dot.compile`](#dictim.dot.compile)  - Namespace for compiling dictim to graphviz' dot.
    -  [`dot`](#dictim.dot.compile/dot) - Converts dictim elements to a (formatted) dot string.
-  [`dictim.flat`](#dictim.flat)  - Namespace for flattening and (re)building dictim.
    -  [`build`](#dictim.flat/build) - Builds a sequence of flat-dictim elements into dictim.
    -  [`flatten`](#dictim.flat/flatten) - Flattens dictim elements into flat-dictim format.
-  [`dictim.format`](#dictim.format)  - Namespace for formatting d2 output of dictim.
    -  [`fmt`](#dictim.format/fmt) - Formats a d2 string.
    -  [`fmt-json`](#dictim.format/fmt-json) - Formats a json string.
-  [`dictim.graphspec`](#dictim.graphspec) 
    -  [`graph-spec->dictim`](#dictim.graphspec/graph-spec->dictim) - A higher level data api for producing dictim which models the data as a graph.
-  [`dictim.json`](#dictim.json)  - Namespace for converting dictim to/ from json.
    -  [`from-json`](#dictim.json/from-json) - Desrializes the json to dictim.
    -  [`to-json`](#dictim.json/to-json) - Serializes the dictim to json.
-  [`dictim.spec`](#dictim.spec)  - Namespace for validating dictim templates and graphspecs.
    -  [`container->data`](#dictim.spec/container->data)
    -  [`container->parent`](#dictim.spec/container->parent)
    -  [`directives`](#dictim.spec/directives)
    -  [`edge`](#dictim.spec/edge)
    -  [`graph-spec`](#dictim.spec/graph-spec)
    -  [`keys-to-keywordize`](#dictim.spec/keys-to-keywordize)
    -  [`keywordize-select-keys`](#dictim.spec/keywordize-select-keys)
    -  [`kstr`](#dictim.spec/kstr)
    -  [`node`](#dictim.spec/node)
    -  [`node->container`](#dictim.spec/node->container)
    -  [`node->key`](#dictim.spec/node->key)
    -  [`normalize`](#dictim.spec/normalize) - keywordizes selected keys to make spec definition simpler.
    -  [`template-spec`](#dictim.spec/template-spec)
    -  [`test-clauses`](#dictim.spec/test-clauses)
    -  [`validate-d2-attrs`](#dictim.spec/validate-d2-attrs) - validates d2 attrs.
    -  [`validate-graphspec`](#dictim.spec/validate-graphspec) - Validates a graphspec.
    -  [`validate-template`](#dictim.spec/validate-template) - Validates a template.
    -  [`vals-to-vector`](#dictim.spec/vals-to-vector)
-  [`dictim.template`](#dictim.template)  - Namespace for handling dictim templates.
    -  [`apply-template`](#dictim.template/apply-template) - Walks the supplied dictim edn and decorates with attrs and top level directives.
    -  [`apply-templates`](#dictim.template/apply-templates) - Merges multiple templates into the supplied dictim, with merge? true.
    -  [`deep-merge`](#dictim.template/deep-merge)
    -  [`postwalk-dictim`](#dictim.template/postwalk-dictim) - Similar to clojure.walk/postwalk but for dictim.
    -  [`prewalk-dictim`](#dictim.template/prewalk-dictim) - Similar to clojure.walk/prewalk but for dictim.
    -  [`remove-attrs`](#dictim.template/remove-attrs) - removes all maps from the nested form.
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
    -  [`test-fn-merge`](#dictim.tests/test-fn-merge) - When passed a sequence of <test> <value> pairs, returns a 1-arity function that evaluates each test against the argument passed to the function and returns the value associated by merging the values of all true test.
    -  [`valid-test?`](#dictim.tests/valid-test?) - Returns true if a data-form test is valid.
-  [`dictim.walk`](#dictim.walk) 
    -  [`keywordize-keys`](#dictim.walk/keywordize-keys) - keywordizes keys in the supplied dictim elements, including attr keys.
    -  [`postwalk`](#dictim.walk/postwalk) - Similar to clojure.walk/postwalk but for dictim.
    -  [`prewalk`](#dictim.walk/prewalk) - Similar to clojure.walk/prewalk but for dictim.
    -  [`stringify-keys`](#dictim.walk/stringify-keys) - converts keys to strings in the supplied dictim elements, including attr keys.
    -  [`walk`](#dictim.walk/walk) - Similar to clojure.walk/walk but refined for dictim.

-----
# <a name="dictim.d2.compile">dictim.d2.compile</a>


Namespace for compiling dictim to d2




## <a name="dictim.d2.compile/d2">`d2`</a><a name="dictim.d2.compile/d2"></a>
``` clojure

(d2 & elems)
```

Converts dictim elements to a formatted d2 string.
   Validates each element, throws an error if invalid.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/compile.cljc#L245-L254">Source</a></sub></p>

## <a name="dictim.d2.compile/opts">`opts`</a><a name="dictim.d2.compile/opts"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/compile.cljc#L26-L26">Source</a></sub></p>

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
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L281-L423">Source</a></sub></p>

## <a name="dictim.d2.parse/label-regex">`label-regex`</a><a name="dictim.d2.parse/label-regex"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L99-L99">Source</a></sub></p>

## <a name="dictim.d2.parse/num-parses">`num-parses`</a><a name="dictim.d2.parse/num-parses"></a>
``` clojure

(num-parses d2 & kvs)
```

Implementation detail: exposed for testing purposes only
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L269-L272">Source</a></sub></p>

## <a name="dictim.d2.parse/parses-d2">`parses-d2`</a><a name="dictim.d2.parse/parses-d2"></a>
``` clojure

(parses-d2 d2 & kvs)
```

Implementation detail: exposed for testing purposes only
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/d2/parse.cljc#L261-L265">Source</a></sub></p>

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
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/flat.cljc#L188-L200">Source</a></sub></p>

## <a name="dictim.flat/flatten">`flatten`</a><a name="dictim.flat/flatten"></a>
``` clojure

(flatten & elems)
```

Flattens dictim elements into flat-dictim format.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/flat.cljc#L157-L166">Source</a></sub></p>

-----
# <a name="dictim.format">dictim.format</a>


Namespace for formatting d2 output of dictim.




## <a name="dictim.format/fmt">`fmt`</a><a name="dictim.format/fmt"></a>
``` clojure

(fmt d2s & {:keys [tab], :or {tab 2}})
```

Formats a d2 string. :tab is the width of one indentation step.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/format.cljc#L49-L74">Source</a></sub></p>

## <a name="dictim.format/fmt-json">`fmt-json`</a><a name="dictim.format/fmt-json"></a>
``` clojure

(fmt-json jss & {:keys [tab], :or {tab 2}})
```

Formats a json string. :tab is the width of one indentation step.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/format.cljc#L77-L94">Source</a></sub></p>

-----
# <a name="dictim.graphspec">dictim.graphspec</a>






## <a name="dictim.graphspec/graph-spec->dictim">`graph-spec->dictim`</a><a name="dictim.graphspec/graph-spec->dictim"></a>
``` clojure

(graph-spec->dictim spec & {:keys [validate? output-format], :or {validate? true, output-format :d2}})
```

A higher level data api for producing dictim which models the data as a graph.
   Takes a graph spec and produces dictim.
   A graph-spec is a map which must have keys:
     :nodes  a sequence of nodes (each of which is an arbitrary (nested) map).
     :edges  a sequence of edges ( ditto ).
     :node->key  the key used to extract a unique value (the id) from each node.
   and optionally can have keys:
     :node-template  see below.
     :edge-template  ditto
     :container->attrs a map of the container (name) to a map of (e.g. d2) attributes *or*
     :container-template see below *and*
     :container->data a map of the container (name) to a map of data representing it.
     :node->container a key applied to each node to determine which container it is in
     :container->parent a map with containers mapped to their parent containers.
     :directives a map of dictim directives to be added to the dictim
     :template a default dictim template to be applied to the dictim (i.e. after
       node-template, edge-template & container-template have been applied *during*
       the formation of the dictim). attributes set by those templates are not
       overridden by the application of :template. A template applied to the resultant
       dicitm is a very different beast to applied as a node-template or edge-template
       since it no longer has the full data descriptions in nodes and edges available
       to it. A template therefore might look like this:
       :template [["and" ["=" "element-type" "shape"]
                           ["matches" "label" "S.+"]]
                 {:class "lemony"}]
       quite is quite different to the below :node-template example

   This function makes no assumptions about whether the of the diagram spec are strings
   or keywords (both work). Similarly keywords and strings both work in specifying the
   nodes and edges data. The only assumption is that the spec is internally consistent.
   e.g. if a node is a map of keywords, then node-template, node->container, etc will
   also  be specified using keywords.

   node-template, edge-template are each sequences of
   test to a map of attrs e.g. style.fill blue in the below example...
   ````
   :node-template [["=" "dept" "Equities"] {"label" ["This dept is %s" "dept"], "style.fill" "blue"}
                    "else" {"label" ["%s" "dept"]}]
   ````
   The test and other instructions are the same as dictim.template.
   For any values in the returned map that require dyanmic values to be interpolated into
   the string from the element meeting the test, e..g. `label` in the example above, use a 
   vector with the string to be interpolated into in the first position followed by keys
   whose values should be looked up from the element and merged into the string. If the
   element is represented by a nested map, instead of a single key, use a vector of keys.

   Interpolation is done by java.util.Formatter.

   Note that `"label"`/ `:label` is a special key name, used to set the element's
   label in the final dictim. The value of label can be an interpolation instruction (e.g. a vector)
   as described above.

   All nodes, edges and containers (specified by :container->data) are arbitrary (nested) maps.
   The key names: 'key' 'label' 'attrs' 'children' 'keys' & 'element-type' must be avoided
   as they are reserved for dictim elements.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/graphspec.clj#L54-L147">Source</a></sub></p>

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
# <a name="dictim.spec">dictim.spec</a>


Namespace for validating dictim templates and graphspecs.




## <a name="dictim.spec/container->data">`container->data`</a><a name="dictim.spec/container->data"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L116-L116">Source</a></sub></p>

## <a name="dictim.spec/container->parent">`container->parent`</a><a name="dictim.spec/container->parent"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L114-L114">Source</a></sub></p>

## <a name="dictim.spec/directives">`directives`</a><a name="dictim.spec/directives"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L118-L120">Source</a></sub></p>

## <a name="dictim.spec/edge">`edge`</a><a name="dictim.spec/edge"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L66-L72">Source</a></sub></p>

## <a name="dictim.spec/graph-spec">`graph-spec`</a><a name="dictim.spec/graph-spec"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L142-L142">Source</a></sub></p>

## <a name="dictim.spec/keys-to-keywordize">`keys-to-keywordize`</a><a name="dictim.spec/keys-to-keywordize"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L18-L20">Source</a></sub></p>

## <a name="dictim.spec/keywordize-select-keys">`keywordize-select-keys`</a><a name="dictim.spec/keywordize-select-keys"></a>
``` clojure

(keywordize-select-keys m keys-to-keywordize)
```
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L24-L45">Source</a></sub></p>

## <a name="dictim.spec/kstr">`kstr`</a><a name="dictim.spec/kstr"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L60-L60">Source</a></sub></p>

## <a name="dictim.spec/node">`node`</a><a name="dictim.spec/node"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L64-L64">Source</a></sub></p>

## <a name="dictim.spec/node->container">`node->container`</a><a name="dictim.spec/node->container"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L112-L112">Source</a></sub></p>

## <a name="dictim.spec/node->key">`node->key`</a><a name="dictim.spec/node->key"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L62-L62">Source</a></sub></p>

## <a name="dictim.spec/normalize">`normalize`</a><a name="dictim.spec/normalize"></a>
``` clojure

(normalize graph-spec)
```

keywordizes selected keys to make spec definition simpler
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L48-L51">Source</a></sub></p>

## <a name="dictim.spec/template-spec">`template-spec`</a><a name="dictim.spec/template-spec"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L145-L145">Source</a></sub></p>

## <a name="dictim.spec/test-clauses">`test-clauses`</a><a name="dictim.spec/test-clauses"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L108-L110">Source</a></sub></p>

## <a name="dictim.spec/validate-d2-attrs">`validate-d2-attrs`</a><a name="dictim.spec/validate-d2-attrs"></a>
``` clojure

(validate-d2-attrs attrs)
```

validates d2 attrs
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L54-L57">Source</a></sub></p>

## <a name="dictim.spec/validate-graphspec">`validate-graphspec`</a><a name="dictim.spec/validate-graphspec"></a>
``` clojure

(validate-graphspec spec output-format)
```

Validates a graphspec. Returns either true or throws an exception with a 
   meaingful error messaage of validation errors.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L178-L187">Source</a></sub></p>

## <a name="dictim.spec/validate-template">`validate-template`</a><a name="dictim.spec/validate-template"></a>
``` clojure

(validate-template template output-format)
```

Validates a template. Returns either true of throws an exception with a
   meaingful error message of validation errors.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L190-L198">Source</a></sub></p>

## <a name="dictim.spec/vals-to-vector">`vals-to-vector`</a><a name="dictim.spec/vals-to-vector"></a>



<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/spec.cljc#L22-L22">Source</a></sub></p>

-----
# <a name="dictim.template">dictim.template</a>


Namespace for handling dictim templates




## <a name="dictim.template/apply-template">`apply-template`</a><a name="dictim.template/apply-template"></a>
``` clojure

(apply-template
 dict
 {:keys [template directives merge? new-priority? all-matching-clauses? validate? output-format],
  :or {merge? false, new-priority? true, all-matching-clauses? false, validate? true, output-format :d2}})
```

Walks the supplied dictim edn and decorates with attrs and top level directives.
   A template is map with the key `:template` and optionally `:directives`, `:merge?`, 
   `:new-priority?` and `:all-matching-clauses`
   The value under the `:template` key can be either:
     - a function that takes an elem and returns the attrs to be added
       to the elem (or nil).
     - a sequence of test and attribute maps  pairs to be applied if the test succeeds.
     A comparison test has the form [<comparator> <accessor> <value>] where:
       - <comparator> is a string, one of 'matches' '=' '!=' 'contains' 'doesnt-contain'
         '>' '<' '<=' or '>='
       - <accessor> is a string, one of 'key' 'label' 'attrs' 'keys' 'children'
         or 'element-type'. Accessors allow you to access values of a dictim element,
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
   `:merge?` If false, new attributes overwrite the original.
    If true, then if `:new-priority?` is true, new attributes have priority over
    old when merged, otherwise old attributes have priority in the merge. 
   directives is a map of attrs to be added at the top level e.g. `{"classes"...}`
   If there are directives in the original dict, the new directives will be merge over them
   if merge? is true, otherwise they will be overwritten.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L60-L126">Source</a></sub></p>

## <a name="dictim.template/apply-templates">`apply-templates`</a><a name="dictim.template/apply-templates"></a>
``` clojure

(apply-templates dict & templates)
```

Merges multiple templates into the supplied dictim, with merge? true.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L129-L136">Source</a></sub></p>

## <a name="dictim.template/deep-merge">`deep-merge`</a><a name="dictim.template/deep-merge"></a>
``` clojure

(deep-merge v & vs)
```
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L40-L47">Source</a></sub></p>

## <a name="dictim.template/postwalk-dictim">`postwalk-dictim`</a><a name="dictim.template/postwalk-dictim"></a>
``` clojure

(postwalk-dictim f element)
```

Similar to clojure.walk/postwalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L28-L31">Source</a></sub></p>

## <a name="dictim.template/prewalk-dictim">`prewalk-dictim`</a><a name="dictim.template/prewalk-dictim"></a>
``` clojure

(prewalk-dictim f element)
```

Similar to clojure.walk/prewalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L34-L37">Source</a></sub></p>

## <a name="dictim.template/remove-attrs">`remove-attrs`</a><a name="dictim.template/remove-attrs"></a>
``` clojure

(remove-attrs dict & {:keys [retain-vars?], :or {retain-vars? false}})
```

removes all maps from the nested form. i.e. attrs and directives.
   If retain-vars? is true, :vars/"vars" attributes will be retained in the dictim,
   since vars can be part of the 'data side' of a piece of dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L139-L157">Source</a></sub></p>

## <a name="dictim.template/walk-dictim">`walk-dictim`</a><a name="dictim.template/walk-dictim"></a>
``` clojure

(walk-dictim inner outer element)
```

Similar to clojure.walk/walk but refined for dictim. Only walks into
   children of elements.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/template.cljc#L16-L25">Source</a></sub></p>

-----
# <a name="dictim.tests">dictim.tests</a>






## <a name="dictim.tests/attrs">`attrs`</a><a name="dictim.tests/attrs"></a>
``` clojure

(attrs elem)
```

Returns the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L47-L49">Source</a></sub></p>

## <a name="dictim.tests/children">`children`</a><a name="dictim.tests/children"></a>




Returns the children elements of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L53-L53">Source</a></sub></p>

## <a name="dictim.tests/element-type">`element-type`</a><a name="dictim.tests/element-type"></a>
``` clojure

(element-type elem)
```

Returns the dictim element type as a string. Either:
   shape, conn, conn-ref, ctr, attrs, quikshape, cmt, empty-lines, list, elements or nil
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L79-L83">Source</a></sub></p>

## <a name="dictim.tests/key">`key`</a><a name="dictim.tests/key"></a>




Returns the key of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L21-L21">Source</a></sub></p>

## <a name="dictim.tests/keys">`keys`</a><a name="dictim.tests/keys"></a>




returns the keys of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L64-L64">Source</a></sub></p>

## <a name="dictim.tests/label">`label`</a><a name="dictim.tests/label"></a>




Returns the label of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L33-L33">Source</a></sub></p>

## <a name="dictim.tests/set-attrs!">`set-attrs!`</a><a name="dictim.tests/set-attrs!"></a>




Sets the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L100-L102">Source</a></sub></p>

## <a name="dictim.tests/set-label!">`set-label!`</a><a name="dictim.tests/set-label!"></a>




Sets the attrs of a dictim element
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L119-L121">Source</a></sub></p>

## <a name="dictim.tests/test-elem">`test-elem`</a><a name="dictim.tests/test-elem"></a>
``` clojure

(test-elem tests elem)
```

Checks that that elem conforms to the tests.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L301-L305">Source</a></sub></p>

## <a name="dictim.tests/test-fn">`test-fn`</a><a name="dictim.tests/test-fn"></a>
``` clojure

(test-fn tests)
```

When passed a sequence of <test> <value> pairs, returns a 1-arity function
   that evaluates each test against the argument passed to the function and
   returns the value associated with the first true test. Either `:else` or `"else"`
   can be used in the second last position to create a catch all clause in the
   function returned.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L333-L342">Source</a></sub></p>

## <a name="dictim.tests/test-fn-merge">`test-fn-merge`</a><a name="dictim.tests/test-fn-merge"></a>
``` clojure

(test-fn-merge tests)
```

When passed a sequence of <test> <value> pairs, returns a 1-arity function
   that evaluates each test against the argument passed to the function and
   returns the value associated by merging the values of all true test.
   Either `:else` or `"else"` can be used in the second last position to
   create a catch all clause in the function returned.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/tests.cljc#L345-L354">Source</a></sub></p>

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

-----
# <a name="dictim.walk">dictim.walk</a>






## <a name="dictim.walk/keywordize-keys">`keywordize-keys`</a><a name="dictim.walk/keywordize-keys"></a>
``` clojure

(keywordize-keys & elems)
```

keywordizes keys in the supplied dictim elements, including attr keys.
   key strings with spaces are not keywordized.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/walk.cljc#L113-L118">Source</a></sub></p>

## <a name="dictim.walk/postwalk">`postwalk`</a><a name="dictim.walk/postwalk"></a>
``` clojure

(postwalk f element)
```

Similar to clojure.walk/postwalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/walk.cljc#L51-L54">Source</a></sub></p>

## <a name="dictim.walk/prewalk">`prewalk`</a><a name="dictim.walk/prewalk"></a>
``` clojure

(prewalk f element)
```

Similar to clojure.walk/prewalk but for dictim.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/walk.cljc#L57-L60">Source</a></sub></p>

## <a name="dictim.walk/stringify-keys">`stringify-keys`</a><a name="dictim.walk/stringify-keys"></a>
``` clojure

(stringify-keys & elems)
```

converts keys to strings in the supplied dictim elements, including attr keys.
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/walk.cljc#L121-L125">Source</a></sub></p>

## <a name="dictim.walk/walk">`walk`</a><a name="dictim.walk/walk"></a>
``` clojure

(walk inner outer element)
```

Similar to clojure.walk/walk but refined for dictim. Only walks into
   children of elements that have children (e.g. :elements/:list/:ctr
    and the top level of attrs
<p><sub><a href="https://github.com/judepayne/dictim/blob/main/src/dictim/walk.cljc#L9-L48">Source</a></sub></p>
