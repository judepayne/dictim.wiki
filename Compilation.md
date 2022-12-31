## Compiling

The `dictim.compile` namespace exposes one public function, `d2` which will convert dictim syntax to a d2 string.


```clojure
user=> (use 'dictim.compile)
nil

;; compiling a multiple connection element
user> (d2 [:a "->" :b "<-" :c "--" :d "hi!" {:a 1}])
"a -> b <- c -- d: hi! {\n  a: 1\n}"

;; two shapes
user> (d2 [:gerbil] [:hamster "Hamster" {:shape "person"}])
"gerbil: \nhamster: Hamster {\n  shape: person\n}"

;; a container for the above
user> (d2 [:rod "Pets" [:gerbil] [:hamster "Hamster" {:shape "person"}]])
"rod: Pets {\n  gerbil: \n  hamster: Hamster {\n    shape: person\n  }\n}"
```


### pre- and post-processing options

Currently there are three keywords that can be passed to `d2` to control the output string:

    :format?    true/ false - is the string properly idented during formatting
    :tab        an integer  - how many spaces wide is each indentation step
    :separator  either ';' or '\n' - the separator character between d2 elements

These keywords must be placed in a map which is the first argument to the `d2` function.

```clojure
user> (d2 {:format? false}
          [:gerbil] [:hamster "Hamster" {:shape "person"}])
"gerbil: \nhamster: Hamster {shape: person\n}\n"
user> (d2 {:format? true}
          [:gerbil] [:hamster "Hamster" {:shape "person"}])
"gerbil: \nhamster: Hamster {\n  shape: person\n}"
;; note the indentation before 'shape'

user> (d2 {:format? false :separator \;}
          [:gerbil] [:hamster "Hamster" {:shape "person"}])
"gerbil: ;hamster: Hamster {shape: person;};"
;; produces a single line string. ';' and '\n' are both valid in d2
````

### validation

Before compilation to d2, the dictim supplied to the `d2` function is validated and an error thrown for the first term that fails validation.