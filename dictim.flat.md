# dictim.flat

## Clojure Library Usage

dictim.flat syntax is unnested; a collection of maps where each map represents a dictim element. The order in which elements occur is unimportant. There is no requirement for example for a container element to occur before the elements it contains.

This syntax, being unnested, may be easier for your programme to both produce and manipulate depending on your use case. After its ready, it can easily be converted in dictim syntax (and onward into d2 or dot) as described in other pages in this wiki.


## dictim.flat syntax


In dictim.flat, every element is represented by an edn map with the same form:

````text
{:type <dictim element type - see below>
 :key <key for the element>
 :meta <a map of all other meta data about the element, e.g. it's label and attrs. This is optional>
 :parent <the key of the parent element (lists and containers). This is optional>
 .. <any other keys you'd like to add.. it's just a map!>}
````

The `type`, `key`, `meta` and `parent` keys don't need to be clojure keywords. The string equivalents are fine.

The type of the element must be a valid dictim element type, i.e. one of:

- `:ctr`/`"ctr"` a container
- `:list`/`"list"` a list
- `:shape`/`"shape"` a shape
- `:cmt`/`"cmt"` a comment
- `:attrs`/`"attrs"` attrs
- `:conn`/`"conn"` a connection
- `:conn-ref`/`"conn-ref"` a connection reference
- `:empty-lines`/`"empty-lines"` empty lines


`:key` is a key generated for the element. For a shape or container, it is its key. For a connection, the connection information as a vector e.g. `[:a "->" :b]`, for a comment, the comment string itself, for an attribute map, the map itself and for a list a sequence of the contained elements' keys.

`:meta` is all the other information needed in the 'dictim format (as opposed to 'flat dictim') element. It's a map with up to thtree keys; `:label`, `index` (only for conn-ref's) and `:attrs`

`:parent` is created during the flattening process (dictim -> flat dictim) and used in the rebuilding process. The value of `:parent` is the key of the container is this is a contained element.


## flattening

Let's say that you want to flatten some dictim:

````clojure
user> (require '[dictim.flat :as flat])
nil
user>  (flat/flatten [:a [:b "B" [:c]]] [:a "->" :b [0] {:style.stroke "ref"}])
({:type :ctr, :key :a}
 {:type :ctr, :key :b, :meta {:label "B"}, :parent :a}
 {:type :shape, :key :c, :parent :b}
 {:type :conn-ref,
  :key [:a "->" :b],
  :meta {:index [0], :attrs {:style.stroke "ref"}}})
````

As you can see in the above example, dictim.flat has a simpler, more homogenous syntax than dictim and could be useful in the following circumstances:

- easy to manipulate. For example, filter out all elements with a `:type` of `:ctr`
- ready for storage. For example storing the diagram in a document store.
- easy to produce programmatically

## building

The `build` function is for building to dictim:

````clojure
user> (flat/build (flat/flatten [:a [:b [:c]]] [:a "->" :b [0] {:style.stroke "ref"}]))
([:a [:b "B" [:c]]] [:a "->" :b [0] {:style.stroke "ref"}])
````

back!
