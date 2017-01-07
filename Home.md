## Terminology

* Component - A self contained rendering component

## Define a component

Any HTML element can be used as a component. It just needs an ID.

`<div id="myComponent">...</div>`

Later in JS you can bring it to life with:

`sj.component("myComponent", { ... })`
