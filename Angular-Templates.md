* There are many ways to structure the code for an application. For Angular apps, we encourage the use of the Model-View-Controller (MVC) design pattern to decouple the code and to separate concerns.

## View and Template

* In Angular, the view is a projection of the model through the HTML template. This means that whenever the model changes, Angular refreshes the appropriate binding points, which updates the view.

* ng-repeat attribute is an Angular repeater directive.

* expressions wrapped in curly braces {{ }} will be replaced by the values of the expressions

* ng-controller - attaches a controller 

* We have specified an Angular Module to load using ng-app="phonecatApp", where phonecatApp is the name of our module. This module will contain the PhoneListCtrl.

![](https://docs.angularjs.org/img/tutorial/tutorial_02.png)


## Model and Controller

* The data model (a simple array of phones in object literal notation) is now instantiated within the PhoneListCtrl controller. The controller is simply a constructor function that takes a $scope parameter

* The controller plays a crucial role. By providing context for our data model, the controller allows us to establish data-binding between the model and the view.

* Presentation, data and logic components are connected as follows :  

     The ngController directive, located on the <body> tag, references the name of our controller, PhoneListCtrl (located in the JavaScript file controllers.js).

     The PhoneListCtrl controller attaches the phone data to the $scope that was injected into our controller function. This scope is a prototypical descendant of the root scope that was created when the application was defined. This controller scope is available to all bindings located within the <body ng-controller="PhoneListCtrl"> tag.

## Scope

* A scope can be seen as the glue which allows the template, model and controller to work together.

* Angular uses scopes, along with the information contained in the template, data model, and controller, to keep models and views separate, but in sync.

* Any changes made to the model are reflected in the view; any changes that occur in the view are reflected in the model.

## Test

* The "Angular way" of separating controller from the view, makes it easy to test code as it is being developed.




     