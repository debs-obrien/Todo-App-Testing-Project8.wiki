The Store function will create a new client side storage object. It will create an empty one if none exists. You need to add the name of your database and a callback function to call back the data. 

* find - finds items based on a query given, this takes a query such as an object and a callback to fire when query has completed running.
* findAll - will retrieve all data from the collection, takes a callback to fire upon retrieving all data
* save - will save the given data to the database. If no item exists it will create one, it it does exist it will update it. You need to pass the data to be updated, the callback to fire after saving and an optional param of ID incase you are updating. 
* remove - will remove an item from the Store based on its ID, takes an ID of the item that you want to remove and a callback to fire after saving
* drop - will drop all the storage, basically wipe clean the database so you can start a fresh