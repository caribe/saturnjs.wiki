We will create a component with an action link and a form as an example for what the library can do.

In this component a "title" is displayed and a link to edit it. Clicking on the link will open a form that on submit it will send the edited title to the API and refreshes the view.

## Our view

So this is our simple view: a title, a link and a form with a field and a submit button.

    <div id="myComponent">
      <h2 name="title"></h2>
      <a href="#!action=edit">Edit title<a>
      <form name="form" method="post" action="#?do=myComponent&action=save">
        <input type="text" name"form_title"/>
        <button type="submit">Send</button>
      </form>   
    </div>

Note that components has an "id", fields in the view have a "name".

## Define the component

Here is the complete component, we will discuss it later.

    sj.component({
      onaction: function(argv) {
        switch (argv.identry) {
                case "get/show":
                  this.render({
                    title: argv.response.title,
                    form: false,
                  });
                  return true;
                case "internal/edit":
                  this.render({
                    form: true
                  });
                return true;
        }
      }
    });

We suppose that things started with a `sj.call("#?do=myComponent")`.
