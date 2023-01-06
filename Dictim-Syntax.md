
Dictim is two formats: 'dictim' and 'flat dictim'. The former is nested and closely matches the structure of d2. 'flat dictim' can be produced from a piece of dictim and is represented as a sequence of Clojure maps. Its flat nature makes it easier to manipulate, for example to break apart for storage.

## Dictim Syntax

Dictim is a series of dictim elements - each one closely matching in syntax their d2 equivalent. The d2 [tour](https://d2lang.com/tour/intro) explains the semantics of the language.

A dictim/ d2 element can be one of four types: shapes, connections, containers and attributes.

### Shapes

The syntax for a shape is:

````text
[<shape-key> <label>(optional) <attribute-map>(optional)]
````

for example:

````Clojure
[:personA "Person A" {:style {:fill "red"}}]
````

which is represented in d2 as:

````text
personA: Person A {style {fill "red"}}
````

The `shape-key` can be either a string or a keyword.
The label should be a string.
The attribute map should be a map whose keys are either keywords or strings, and whose values are either strings or numbers.

In dictim, the elements of a shape are laid out in a Clojure vector.

Examples with the optional parts missing:

````Clojure
[:personA "Person A" {:style {:fill "red"}}]
[:personA "Person A"]
[:personA {:style {:fill "red"}}]
[:personA]
````

are all valid shapes.

### Connections

There are two types of connections; single connections and multiple connections.

#### Single Connections

Syntax:

````text
[<key1> <direction> <key2> <label>(optional) <attribute-map>(optional)]
````

for example:

````Clojure
[:personA "--" :personB "brothers" {:style.stroke-width 2}]
````

which is represented in d2 as:

````text
personA -- personB: brothers {style.stroke-width: 2}
````

`key1` and `key2` must each be either the key of a shape or a container
`direction` must be one of "<>" "--" "<-" "->"

#### Multiple Connections

Multiple connections are expressed all in one go..

Syntax:

````text
[<key1> <dir1> <key2> <dir2> <key2> ... <keyN>  <label>(optional) <attribute-map>(optional)]
````

for example:

````Clojure
[:a "<-" :b "->" :c "children" {:style.stroke-width 2}]
````

which is represented in d2 as:

````text
a <- b -> c: children {style.stroke-width: 2}
````

Multiple connections share the same label and attributes if those are specified.


### Containers

The syntax for containers is the same as for shapes, except that at the end goes the set of contained (other) elements, which may be of any number and each of any of the four types.

Syntax:

````text
[<ctr-key> <label>(optional) <attribute-map>(optional) <nested elem1> <nested elem2> ... <nested elemN>]]
````

for example:

````Clojure
[:family1 "The Jones'" {:style {:fill "red"}}
  [:personA "Henrick"]
  [:personB "Michael"]
  [:personA "--" :personB "brothers"]]
````

which in d2 is:

````text
family1: The Jones' {
  style:  {
    fill: red
  }
  personA: Henrick
  personB: Michael
  personA -- personB: brothers
}
````

Containers may nest other containers which may nest ... and so on.


### Attributes

We've seen attibutes already; attribute maps can belong to shapes, connections and containers to specify d2 rendering instructions.

They can also appear at the top level, i.e. an attribute map can exist as a top level element.

An example is the :direction/ direction: reserved keyword, e.g.

````Clojure
{:direction "right"}
````

which compiles to the d2:

````text
direction: right
````

### Comments

In d2 comment lines are started with the character `#`.

Dictim uses a two element vector where the first element is `:comment` and the second a string to model a comment.

````Clojure
[:comment "Hans, accused of cheating"]
````

In d2:

````text
"# Hans, accused of cheating"
````


### Reserved d2 keywords

Something to watch out for!

d2 has a number of reserved keywords which are worth avoiding when you name the keys in shapes and containers.

The list of reserved keywords:

'shape' 'label' 'source-arrowhead' 'target-arrowhead' 
'near' 'icon' 'width' 'height' 'constraint' 'direction'
'style'

and sub-keys of style....
 'opacity' 'fill' 'stroke' 'stroke-width' 
'stroke-dash' 'border-radius' 'font-color' 'shadow' 
'multiple' '3d' 'animated' 'link'

For details of what these all do, please see the d2 [tour] (https://d2lang.com/tour/intro) of the d2 language.


## Flat Dictim syntax

In flat dictim, every element is represented by a Clojure map with the same form:

````text
{:type <element type i.e. :shape/:ctr/:conn/:cmt/:attrs>
 :key <key for the element>
 :meta <a map of all other meta data about the element, e.g. it's label and attrs>
 :posn <a vector of integers to help with (re)assembly to dictim>
 .. <any other keys you'd like to add!>}
````

The flat, homogenous nature of the syntax makes it easier to manipulate than dictim.

The `dicitim.flat` namespace has utility functions for disassembling dictim to flat dictim, (re)assembling it and for inserting and deleting elements.

`:key` is a key generated for the element. For a shape or container, it is its key. For a connection, the connection information as a vector e.g. `[:a "->" :b]`, for a comment, the comment string itself and for an attribute map, the hash of the map.

`:meta` is all the other information needed in the 'dictim format (as opposed to 'flat dictim') element. It's a map with up to two keys; `:label` and `:attrs`

`:posn` is created and used by the utility functions in the `dictim.flat` namespace in the process of converting between 'dictim' and 'flat dictim' formats. It is a vector of integers which indicates the element's (nested) position in the equivalent piece of dictim.

Other keys can be inserted into 'dictim flat', perhaps further meta data that you require. They will be ignored when a piece of 'flat dictim'.

Please see the [Uitilties](https://github.com/judepayne/dictim/wiki/Utilities) page for more information about working with flat dictim.
