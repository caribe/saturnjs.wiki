## Terminology

* Component - A self contained rendering component
* Container - A special type of component used to switch between views
* Action - Any kind of interaction managed locally by the app logic
* Request - Any kind of interaction that needs a communication to the remote endpoint

## Define a component

Any HTML element can be used as a component. It just needs an ID.

`<div id="myComponent">...</div>`

Later in JS you can bring it to life with:

`sj.component("myComponent", { ... })`

## Actions

Actions are defined in HTML with the _#!_ marker. To avoid problems with js events we suggest to use it with A and FORM tags.

For example we can set a class on the body tag when on user click. So we need a link with an action marker.

    <div id="myComponent">
         <a href="#!menu">Open menu<a>
    </div>

The component will manage it.

	sj.component("myComponent", {
		onaction: function(ev, target) {
			switch (target.hash.substring(2)) {
				case "menu":
					document.body.classList.add("menu");
					break;
			}
		}
	})
