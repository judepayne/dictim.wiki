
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

Compiling dictim is fast, supporting the generation of new diagrams quickly.

### validation

Before compilation to d2, the dictim supplied to the `d2` function is validated and an error thrown for the first term that fails validation.