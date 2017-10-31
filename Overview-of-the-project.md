The todo app is an application that lets you create a list of todos. Features include:
* create todo
* edit todo by double clicking
* delete todo
* toggle all todos as completed
* clear completed todos
* filter todos by all, active and completed.

This application is built using an MVC framework meaning that the model view and controller are all separate. The controller acts as the glue between the model and view and they only talk to each other through the controller.

App.js is the beginning of the application and it creates the todo object and initialises the controller, model, store, template and view. Helper.js is a file that contains some global functions such as the window object and some shorter abbreviations for query selector and query selector all. The $on and $delegate functions can be found here.

After initialising app.js will fire 2 events, ‘load’ and ‘hashchange’. When it is called it will set the view using the hashtag to know if the page is to be show is of the route all, active or completed and this way it knows which items to display using the function updateFilterSearch.

This calls the model which will take the different elements from the storage. Model is a function which will render the items and the view to display those items. This then goes back to the controller and goes back to the view to update other things like the number element (getCounter) of how many items are left, which route to highlight and to display the clear completed button.

The controller has all the events that will be initialised such as clear completed or add new items. Depending on which one is called it will fire that event. All the events that don’t have a button will be normal events and are called with $on. Other events are triggered using $delegate such as the x to delete the todo. This puts the event on the task List as opposed to on the x element so that every time the task list will fire, this event will look at which one it is referring to (which task/todo).

All -  Active  - Completed 
Every time the hash changes (the route) we fire an event depending on if the all, active or completed events have been fired.

The template will display the items using template.js which calls from view.render using show method. This displays the template for each todo, the clear completed button and the item counter which counts how many todos are left. 