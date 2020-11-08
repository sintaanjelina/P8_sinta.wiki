Bugs found through developer tools console are: 
1. Typo mistake:
    * Controller.prototype.adddItem at js/controller.js(line 95)
       > Fix Become : Controller.prototype.addItem
2. Missing files:
    * learn.json file not found when base.js try to get file on line 248
       > Fixed become : Create learn.json inside todo-list-app
3. Associated label to the input with class not id:
    * `<input class="toggle-all" type="checkbox">`
      `<label for="toggle-all">Mark all as complete</label>`
       > Fixed become: `<input class="toggle-all" id="toggle-all" type="checkbox"> `