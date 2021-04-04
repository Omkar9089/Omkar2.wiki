Update the application
Estimated reading time: 3 minutes

As a small feature request, we’ve been asked by the product team to change the “empty text” when we don’t have any todo list items. They would like to transition it to the following:

* You have no todo items yet! Add one above! 

Pretty simple, right? Let’s make the change.

## Update the source code🔗

1. In the `src/static/js/app.js` file, update line 56 to use the new empty text.

` -                <p className="text-center">No items yet! Add one above!</p>`

` +                <p className="text-center">You have no todo items yet! Add one above!</p>`



2. Let’s build our updated version of the image, using the same command we used before.
` docker build -t getting-started .`
