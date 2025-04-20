## What is dictim?

dictim is a bridge between Clojure/script and the d2 and dot declarative diagram languages.

It has several parts:

- A syntax for describing d2 using Clojure vectors and maps. This syntax is called 'dictim syntax'.
- A secondary unnested syntax called 'dictim-flat syntax' which can be converted to and from dictim syntax.
- A compiler for converting dictim syntax Clojure data structures into d2 strings.
- A parser for reading d2 strings and converting into dictim syntax Clojure data structures.
- a formatter for formatting d2 strings. This is usually invoked on the output of the compilation step.

dictim is a 'building block' library, designed to be built upon by other libraries.

## Motivation

<img align="left" src="img/diagram-dream.png" width="250px">

Producing diagrams dynamically is super powerful when those diagrams are trying to represent aspects of a complex, fast moving system.

For example, say you're working in Technology in a large organization which has hundreds of applications and thousands of flows of data betwen them, then it's very hard to keep up with a set of fixed, statically maintained architecture diagrams that probably don't show the exact view you were looking for.

A better approach would be to collect and maintain the metadata about the applications and flows and then dynamically produce diagrams of selections of that metadata on the fly.

[d2](https://github.com/terrastruct/d2) is a toolkit for producing (technology) architectural diagrams from a text description (the [d2 language](https://d2lang.com/tour/intro/)). The text description is a great building block, but is isn't data in a programming language environment, so still has to be produced either by hand or by something else.

dictim is the something else if you're working in Clojure/script. You can write a program to gather the metadata you're trying to diagram, convert it into dictim and then use this library to produce the d2 on the fly. If the diagram is then updated in the Terrastruct gui, then you can go back from the updated d2 description to dictim and update your metadata stores.

Dictim is designed for others to build on top of rather than as an end in itself, very much like [hiccup](https://github.com/weavejester/hiccup) is to html in the Clojure/script world.

[dictim.graph](https://github.com/judepayne/dictim.graph) is an example of building on top of dictim. It's a library for converting a graph representation of your data into dictim.

[dictim.cookbook](https://github.com/judepayne/dictim.cookbook) has some example recipes for using dictim.