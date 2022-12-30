## Motivation

Producing diagrams dynamically is super powerful when those diagrams are trying to capture a complex, fast most target.

<img align="left" src="img/diagram-dream.png" width="250px">

For example, say you're working in Technology in a large organization which has hundreds of applications and thousands of flows of data betwen them, then it's very hard to keep up with a set of fixed, statically maintained diagrams that probably don't show the exact view you were looking for.

A better approach would be to collect and maintain the metadata about the applications and flows and then dynamically produce diagrams of selections of that metadata on the fly.

[d2](https://github.com/terrastruct/d2) is a toolkit for producing (technology) architectural diagrams from a text description (the [d2 language](https://d2lang.com/tour/intro/)). The text description is a great building block, but is isn't data in a programming language environment, so still has to be produced either by hand or by something else.

Dictim is the something else if you're working in Clojure/script. You can write a program to gather the metadata you're trying to diagram, convert it into dictim and then use this library to produce the d2 on the fly. If the diagram is then updated in the Terrastruct gui, then you can go back from the updated d2 description to dictim and update your metadata stores.

Dictim is designed for others to build on top of rather than as an end in itself, very much like [hiccup](https://github.com/weavejester/hiccup) is to html in the Clojure/script world.

[graphdict](https://github.com/judepayne/graphdict) an example of building on top of dictim