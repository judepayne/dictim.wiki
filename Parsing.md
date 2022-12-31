## Parsing

The `dictim.parse` namespace exposes one public function `dictim` for converting a d2 string to dictim syntax.

````Clojure
user> (use 'dictim.parse)
nil
user> (dict "gerbil: ;hamster: Hamster {shape: person;};")
(["gerbil" ""] ["hamster" "Hamster" {"shape" "person"}])
````

`dict` can take keyword arguments for `key-fn` and `label-fn` to convert keys and labels.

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

The syntax of d2 is quite minimal. For example the parser can only tell the difference between shapes and attribute maps by knowing all of the d2 reserved keywords, so again it is worth noting that shapes, connections and containers should nver use keys which are d2 reserved keywords as detailed on the Dictim Syntax wiki page.

Each element in d2 must be separated by a valid separator character, either ; or \n.