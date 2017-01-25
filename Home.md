SaturnJS is a Javascript library, not really a framework, to make common tasks in single-page web applications more simple. It is really simple to learn and does not force you to strange behaviors, but uses a few conventions.

## Single-page web applications?

[Single page applications](https://en.wikipedia.org/wiki/Single-page_application) (SPA) are web application that use a single HTML file width a bunch of views displayed to the user. The advantage is a better user experience without annoying page reloads.

This kind of patters is also used by [Apache Cordova](https://en.wikipedia.org/wiki/Apache_Cordova), a framework to build hybrid mobile applications.

## SaturnJS implements the Model-View-Controller pattern

Because in fact it is what you need. And as you can imaging the View is HTML, the Controller is Javascript and the Model is a remote API you will communicate with.

### The View

Any HTML block element can be used as a view in SaturnJS, but in most cases a `<div>` will be the best choice. So a View will be a simple subtree in your document and will look like this snipped:

    <div id="myComponent">
         <a href="#!menu">Open menu<a>
    </div>

Please note that SaturnJS views cannot contain any logic, not even conditionals, so thay cannot be defined as HTML templates. The only real construct are loops, but we will talk about them later.

### The Controller

Controllers are Javascript classes that contains all the logic. They will implement some method to do what you need, but still remaining very simple.

`sj.component("myComponent", { ... })`

### The Model

As said before SaturnJS does not really contain a model. Data is intended to be fetched from a remote API in JSON format. So you have to create an API for your application that interacts with your database.

## Start working with SaturnJS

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
