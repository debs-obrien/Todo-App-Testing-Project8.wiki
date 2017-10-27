This file creates a new Model instance and hooks up the storage / database

* create - creates a new todo Model
* read - finds and returns a model in storage, if no query is specified it will return all
* update - updates a model by giving it an ID, data to update and a call back to fire when completed and saves it in storage
* remove - removes a  model from storage needs an ID of the model to remove and the callback to call when the removal function is complete
* removeAll - will remove all data from storage, takes a callback which is fired when all data is removed
* getCount - returns a total count of all the todos
