### Todo-list-app Brief
![todolist-app](https://drive.google.com/file/d/1W-t7xlFjzNaRcLB6azz-zwIYQmrNJ6n8/view?usp=sharing)

Todo-list-app is an application for tasks list management. This app allows us to add a new task to todo-list, update the task, delete the task, and change the state of the task to completed or active. This app build with minimalist design and basic todo-list-app functionality.

This app is created using MVC design pattern in Javascript which separates data logic (Model), display functionality (View), and connect them with Controller. 
Model : contains local storage object and prototypes function to manage (create, update, remove, count) it for todolist-app tasks data in browser. It defines data management of the app.
View : contains DOM element and its structure manipulation functionality that represent displays and user interactions.
Controller : contains prototypes function for controlling interactions between Model and View. Controller functions do listens to user actions from view, converting input from View, then calling Model to perform requested operations, and calling View to display results from Model.
