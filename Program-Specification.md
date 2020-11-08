### Program Specification
- index.html is the entry point of this todomvc application.
- Index.css is the css styles of this todomvc application.
- Base.css is the common style of this todomvc application. - App.js creates the instance of todo application and initiate object needed like the 
storage, Model, View, and Controller Object.
- Store.js creates the data storage object using local session storage and manages 
it with functions.
- Helper.js contains helper functions for query selector, event listener wrapper, 
and handler attach or delegate.
- Template.js contains template function to escape characters, display list items, 
change button states.
- Controller.js creates controller objects that connect interaction between Model 
and View with its prototypes such as :
    * setView to loads and initialize the view,
    * showAll to displays all items in the todo-list,
    * showActive to renders uncompleted tasks,
    * showCompleted to renders completed tasks,
    * addItem to creates new todo task, saving it in the local storage by adding ID,
    * editItem to starts editing mode of todo task by matching with the correct ID,
    * editItemSave to successfully edits item and save the changing by using matched ID,
    * editItemCancel to cancels the item editing mode,
    * removeItem to removes item from to-do-list and storage by using its ID as a parameter,
    * removeCompletedItems to removes all completed tasks,
    * toggleComplete to gives ID and updates the state of completeness of task in the storage,
    * toggleAll to change the state of completeness of the tasks: on/off
- Model.js to create model objects and connects it with storage object and provide 
prototypes such as :
    * create to creates a new todo model and saves it in the storage,
    * read to finds and returns a model in storage, if the query isn’t given, returns everything,
    * update to updates a model, every action based on unique ID,
    * remove to removes a model from storage,
    * removeAll to removes all data from storage,
    * getCount to counting active, completed and total tasks by finding the in the storage.
- View.js to create View Object to manipulate DOM attached to user interaction 
such as :
    * bind to takes a todo application event and registers the handler,
    * render to renders the given command with the options.