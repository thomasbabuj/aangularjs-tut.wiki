Welcome to the aangularjs-tut wiki!

* The ng-app attribute represents an Angular directive named ngApp (Angular uses spinal-case for its custom attributes and camelCase for the corresponding directives which implement them).

* Angular expression is a JavaScript-like code snippet that is evaluated by Angular in the context of the current model scope, rather than within the scope of the global context (window).

* There are 3 important things that happen during the app bootstrap:

    1. The injector that will be used for dependency injection is created.

    2. The injector will then create the root scope that will become the context for the model of our application.

    3. Angular will then "compile" the DOM starting at the ngApp root element, processing any directives and bindings found along the way.

Once an application is bootstrapped, it will then wait for incoming browser events (such as mouse click, key press or incoming HTTP response) that might change the model. 

![](https://docs.angularjs.org/img/tutorial/tutorial_00.png)

