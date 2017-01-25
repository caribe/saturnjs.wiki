The user interacts with the application by clicking on anchors and by submitting forms. This actions are driven by SaturnJS checking some specific markers.

When an action is called SaturnJS will do some work and then calls the component's onaction handler passing the data.

## External actions

When you need to send a request to your API you have to use the `#?` marker:

`<a href="#?do=myComponent&action=edit">Edit</a>`

This will tell SaturnJS to make a request to the API endpoint passing a "do" and an "action" param. The API will reply in JSON:

    {
      "component": "myComponent",
      "action": "edit",
      "error": false,
      "method": get,
      "response": {
        "name": "Foo"
      }
    }

This response will be passed to the myComponent's "onaction" handler.

SaturnJS will also add to this response a "identry" field as a concatenation of method and action. So in the previous example we will have identry = "get/edit". This is useful in the onaction handler because we can use a simple "switch" statement to execute the right code for the action. In the case of a POST request we would have "post/edit".

## Internal actions

If you want to call a component action without the need of a API request you have to use `#!` marker.

`<a href="#!do=myComponent&action=show">Show</a>`

Again the action will be passed to the component's onaction handler, this time with a "internal/show" identry.

## Call actions programmatically

Need to call an action from your logic? That's easy too: `sj.call("#!do=myComponent&action=callme")`

## Keep action calls clean

SaturnJS will take care of your calls and set default values for parameters. So if you omit the "do" parameter it will set to the current component. If you omit the "action" it will be set to "action".

This allows you to avoid annoying redundant parameters, especially the "do" parameter.
