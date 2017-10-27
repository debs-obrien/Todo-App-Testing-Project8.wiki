This file has the code for the Controller Function 
It takes a model and view and acts as the controller between them

* setView - loads and initialises the view
* showAll - gets all todos and displays them
* showActive - shows all active todos
* showCompleted - shows all completed tasks
* addItem - adds the item - needs a title passed into it
* editItem - triggers the item editing mode
* editItemSave - finishes the item editing mode and saves
* editItemCancel - cancels the item editing mode
* removeItem - removes an item - needs an id passed to it so as to know which todo to remove
* removeCompletedItems - will remove all completed items from the list
* toggleComplete - toggles the item between completed and not completed - need to pass an id to know which to toggle/update
* toggleAll - will take all todos and make them complete or incomplete depending on their status
* _updateCount - update the number of todos remaining
* _filter - filters the todos based on the route [All|Active|Completed]
* _updateFilterState - updates the filter navigation selected states for [All|Active|Completed]
