The Component's render method is the magic of SaturnJS. It takes some data and will modify your view in the most obvious manner.

## A simple example

Here a simple example:

    this.render({
      field1: "text",
      field2: {
         _: "text",
         attr: "value",
      },
      field3: false,
      _: { className: "class1" },
      field4: [
        { "field4loop": "text1" },
        { "field4loop": { _: "text2", className: "class2" },
        { _: { className: "class3" }, "field4loop": "text3" },
      ],
    })

SaturnJS will first search HTML elements with name set to "field1". Since we passed a string it will set the first text node of the element to that value or, if the element is an INPUT, the value attribute.

Then it will search for "field2" named element. This time we passed an object, so SaturnJS will use them as attributes for the element, except for the "_" (underscore) field that will we treated as text as for "field1".

And then "field3" that has a boolean. This means the element has to be hidden. A true value will show the element again.

After "field3" there is an underscore key. This represents the main element of the component, that one with the "id".

## Loops

Wait! And "field4"? We passed an array, so SaturnJS knows we want to render a loop. This is a special case and the HTML has to be structured in a certain way:

    <ul name="field4">
      <li hidden><span name="field4loop"></span></li>
    </ul>

SaturnJS will take the first element of "field4", which is typically hidden for convenience, clone it for every array item rendering the fields, and then append the clones to the parent element. So in this case the UL will have a list of LI as expected. Note that the first LI will be preserved because SaturnJS will need it again if a new render is called.

If you want to change something on the LI you have to refer to it with an underscore as seen before.

## Things to take in mind

The render magic does not know what the view contains, so it will change only the element who's name is in the data object. So you can easily do partials renders of your view.

And if you try to change an elements that does not exists an error will be logged.

At the same time the render magic will search for every element with that name. So you can use the same name attribute for more than one element in your view.
