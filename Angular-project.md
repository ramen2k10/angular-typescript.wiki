# Indian_Festival_App
### Angular CLI Commands for configure the project:
* Project creation - ng new indian_festival_app --skip-git --no-strict --routing false --standalone false
* Install the bootstrap - npm install --save bootstrap@3
* update the CSS style - Open 'angular.json' -> add the line -  "node_modules/bootstrap/dist/css/bootstrap.min.css"
* run the project - ng serve

## Project Description:


***


Project contains components -
* Header
* Festivals (Parent component)
   > Seasonal festival
     > Festival list
       > Festival Item
   > Regional festival
     > Festival list
       > Festival Item
   > Monthly Festival
     > Festival list
       > Festival Item
   > Festival details
     > Manage item
* Custom Festival

### Angular concept:
* Header component contains a data binding concept @Output - This will help when the Header option is clicked [Seasonal, Regional, Monthly Festival] the a click event is handled. The click event contain a string which carry the info about the selected page string
  > (click)="selectFestivalOption('seasonal')" this info further emitted to the other component


