
## Templates

Templates are a way to separately handle the data part of a piece of data from the attributes that control how it is rendered.

The `dictim.template` namespace has two core functions.

### Adding a styling template to a piece of dictim.

`add-styles` is a function that takes a piece of dictim, and template and directives and merges them together into the final dictim, ready for conversion into d2 (or dot).

A template is in essence a function that selectively adds attrs to the elements in the dictim according to conditions that you define.

To build these conditions, `dictim.template` exposes several 'accessor' functions for extracting values from each element. These are:

  - `key` returns the key of the element for shapes and containers
  - `keys` returns a sequence of keys for connections
  - `label` returns the label of an element
  - `children` returns the child elements of an element (for containers and the top level collection of elements itself)
  - `attrs` returns the current attrs of an element
  - `element-type` returns the type of an element, either: "shape" "conn" "conn-ref" "ctr" "attrs" "quikshape" "cmt" "empty-lines" "list" or "elements"

Using these accessor functions you can supply a template as a function that takes an element and returns new attrs to be added to that element. For instance, your template function might look like:

````clojure
(require '[dictim.template :as tp])

(def my-template
  (fn [elem]
    (cond
       (= (tp/key elem) "shape_P112")   {:style.fill "red"}
       (= (tp/element-type elem) "ctr") {:style.fill "blue"})))
````

Always put the more specific conditions first.

Directives are top level attrs that should be added to the sequence of dictim elements, for example `vars`, `classes`, `direction` etc and are expressed as a single map.


When a tempplate and (optionally) directives are supplied to `add-styles` along with a piece of dictim, the template function is used to 'decoarate' the dictim and directives are added in at the end.

A template does not need to be supplied as a function. For over the wire scenarios, a simple data format can be used to express conditions. For example the above template can be rewritten as:

````clojure
(def my-template
  '(["=" "key" "shape_P112"] {:style.fill "red"} ["=" "element-type" "ctr"] {:style.fill "blue"})
)
````

i.e. as a sequence of <condition> <attr> pairs.

Conditions can use "and" and "or" operators and be arbitrarily nested. For instance:

````clojure
["and" ["=" "label" "application"] ["or" ["=" "key" "p_110"] ["=" "key" "p_113"]]]
````

is a valid condition.

Rather than just `"="`, you can also use any of the comparators `"="` `"!="` `"contains"` `"doesnt-contains"` `">"` `"<"` `"<="` `">="`

### Removing styles

To remove all attrs from a piece of dictim (and return just the data part), use the `remove-styles` function in the same namespace.

`"vars"` cross over the rule that in dictim maps `{ }` are used for just styling instructions and vectors `[ ]` for everything else. When `"vars"` are defined as a directive in a piece of dictim, the value of the vars defined can be dereferenced in either attrs or in the data part, e.g. an element's label.

So, the `remove-styles` function can take a keyword argument `:retain-vars?` which when true keeps any `"vars"` directives in the dictim.