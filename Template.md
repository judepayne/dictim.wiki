
## Templates and Tests

Templates are a way to separately handle the structual part of a dictim diagram spec (e.g. the shapes, containers and connections) from the attributes that control how it is styled.

Tests are a building block of template; the way to control which elements in a dictim diagram spec have styling attributes added to them.

### Adding a styling template to a dictim diagram spec

`add-styles` in `dictim.template` is a function that takes a piece of dictim, a template and directives and merges them together into the final dictim, ready for conversion into d2 (or dot).

A template is in essence a function that selectively adds attrs to the elements in the dictim according to tests that you define.

To build these tests, `dictim.tests` exposes several 'accessor' functions for extracting values from each element. These are:

  - `key` returns the key of the element for shapes and containers
  - `keys` returns a sequence of keys for connections
  - `label` returns the label of an element
  - `children` returns the child elements of an element (for containers and the top level collection of elements itself)
  - `attrs` returns the current attrs of an element
  - `element-type` returns the type of an element, either: "shape" "conn" "conn-ref" "ctr" "attrs" "quikshape" "cmt" "empty-lines" "list" or "elements"

Using these accessor functions you can supply a template as a function that takes an element and returns new attrs to be added to that element. For instance, your template function might look like:

````clojure
(require '[dictim.tests :as t])

(def my-template
  (fn [elem]
    (cond
       (= (t/key elem) "shape_P112")   {:style.fill "red"}
       (= (t/element-type elem) "ctr") {:style.fill "blue"})))
````

Always put the more specific tests first.

Directives are top level attrs that should be added to the sequence of dictim elements, for example `vars`, `classes`, `direction` etc and are expressed as a single map.

When a tempplate and (optionally) directives are supplied to `add-styles` along with a diagram spec, the template function is used to decoarate the dictim and directives are added at the front of the spec.

A template does not need to be supplied as a function. For over the wire scenarios, a simple data format can be used to express the test to be applied to each element. For example the above template can be rewritten as:

````clojure
(def my-template
  '(["=" "key" "shape_P112"] {:style.fill "red"} ["=" "element-type" "ctr"] {:style.fill "blue"})
)
````

i.e. as a sequence of <condition> <attr> pairs.

Tests can use "and" and "or" operators and be arbitrarily nested. For instance:

````clojure
["and" ["=" "label" "application"] ["or" ["=" "key" "p_110"] ["=" "key" "p_113"]]]
````

is a valid test.


Available comparators are: `"="` `"!="` `">"` `"<"` `">="` `"<="` `"contains"` `"doesnt-contain"` and `"matches"`

`">"` `"<"` `">="` `"<="` are for comparing numeric values, and `"contains"` `"doesnt-contain"` checking membership of a collection (e.g. a Clojure vector or a json array).

A `"matches"` test takes the form:

````clojure
["matches" <accessor> <regex-string>]
````

for example

````clojure
["matches" "label" "Se.+"]
````

would form a regex from `"Se.+"` ('Se' followed by one or more characters of type) and attempt to match the label of each element in the dictim diagram spec as it is walked by `add-styles`.

For working with data format tests, a couple of utility functions are exposed by the `dictim.tests` namespace: `valid-test?` and `test-elem`


Usage:

````clojure
user> (require '[dictim.tests :as t])
nil
user> (t/valid-test? ["=" "key" "apples"])
true
user> (t/test-elem ["=" "key" "apples"] ["apples" "Fresh juicy apples" {:style.fill "green"}])
true
````

Putting it all together, here's an example of styling a diagram spec.


````clojure
user> (require '[dictim.template :as tmp])
nil
user> (def edn
	'(["Process View"
	   ["p113"
	    ["app14149" "Solar Wind"]
	    ["app14027" "Leventine Sky"]]
	   ["p114"
	    ["app14181" "eBed"]
	    ["app14029" "Storm"]]
	   ["p113" "->" "p114" "various flows"]]))
#'user/edn
user> (def template
         '(["and" ["=" "element-type" "shape"]
             ["or" ["=" "key" "app14181"] ["=" "key" "app14027"]]] {:class "lemony"}
           ["and" ["=" "element-type" "shape"]] {:style {:fill "'#f7f6f5'"}}))
#'user/template
user> (def dirs
        {:direction :right
         :classes
         {"lemony"
          {:style
           {:fill "'#ebe96e'"
            :border-radius 5}}}})
#'user/dirs
user> (tmp/add-styles edn template dirs)
({:direction :right}
 {:classes {"lemony" {:style {:fill "'#ebe96e'", :border-radius 5}}}}
 ["Process View"
  ["p113"
   ["app14149" "Solar Wind" {:style {:fill "'#f7f6f5'"}}]
   ["app14027" "Leventine Sky" {:class "lemony"}]]
  ["p114"
   ["app14181" "eBed" {:class "lemony"}]
   ["app14029" "Storm" {:style {:fill "'#f7f6f5'"}}]]
  ["p113" "->" "p114" "various flows"]])
````

### Removing styles

To remove all attrs from a piece of dictim (and return just the data part), use the `remove-styles` function in the same namespace.

`"vars"` cross over the rule that in dictim maps `{ }` are used for just styling instructions and vectors `[ ]` for everything else. When `"vars"` are defined as a directive in a piece of dictim, the value of the vars defined can be dereferenced in either attrs or in the data part, e.g. an element's label.

So, the `remove-styles` function can take a keyword argument `:retain-vars?` which when true keeps any `"vars"` directives in the dictim.