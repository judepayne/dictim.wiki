
The `dictim.parse` namespace exposes one public function `dictim` for converting a d2 string to dictim syntax.


````Clojure
user> (use 'dictim.parse)
nil
user> (dictim "gerbil \nhamster: Hamster {shape: person}")
(["gerbil"] ["hamster" "Hamster" {"shape" "person"}])
````

`dictim` can take keyword arguments for `key-fn`, `label-fn` and `reduce-fn` to convert keys and labels and to apply a final processing to the dictim parsed from a piece of d2.


````Clojure
user> (dictim
        "ctr: Container {
	gerbil: ;hamster: Hamster {shape: person;};a->b: {link: 23}};"
	:key-fn keyword)
([:ctr
  "Container"
  [:gerbil]
  [:hamster "Hamster" {:shape "person"}]
  [:a "->" :b {:link "23"}]])

````

`reduce-fn` is a function of two arguments. If supplied, reduce-fn is applied in a reduction over all the elements that have been parsed. This is useful for manipilating elements before they are returned. For example, maybe for elements that have been collected inside a `:list` element, they should be flattened out and the list structure lost.


````Clojure
      (dictim (slurp \"in.d2\")
              :reduce-fn
              (fn [acc cur]
                (if (= :list (-> cur meta :tag))
                  (vec (concat acc (rest cur)))
                  (conj acc cur)))
              :key-fn keyword)

````

As per the Syntax page, multiple d2 elements are allowed on one line when separated with a `;`. Mostly, having elements on one line doesn't mean anything special in d2, but the exception is when multiple shapes are specified on a single line inside a sequence diagram. There the order of the shapes conveys the order in which you'd like the actors in the sequence diagram [laid out](https://d2lang.com/tour/sequence-diagrams#ordering).

As the purpose of dictim is to capture the content and layout of a piece of d2 faithfully using Clojure data structures, the parser captures multiple elements on a line inside a `[:line .. <elems>..]` vector.



The syntax of d2 is quite minimal. For example the parser can only tell the difference between shapes and attribute maps by knowing all of the d2 reserved keywords, so again it is worth noting that shapes, connections and containers should nver use keys which are d2 reserved keywords as detailed on the Dictim Syntax wiki page.

Each element in d2 must be separated by a valid separator character, either ; or \n.