* let's fetch a larger dataset from our server using one of Angular's built-in services called $http. 

* Angular's dependency injection (DI) to provide the service to the PhoneListCtrl controller.

## Controller

* We'll use Angular's $http service in our controller to make an HTTP request to your web server to fetch the data in the app/phones/phones.json file.

* $http is just one of several built-in Angular services that handle common operations in web apps.

*  Angular injects these services for you where you need them and services are managed by Angular's DI subsystem.

* Dependency injection helps to make your web apps both well-structured (e.g., separate components for presentation, data, and control) and loosely coupled (dependencies between components are not resolved by the components themselves, but by the DI subsystem).

* $http makes an HTTP GET request to our web server, asking for phones/phones.json

* The $http service returns a promise object with a success method

* To use a service in Angular, you simply declare the names of the dependencies you need as arguments to the controller's constructor function

* Angular's dependency injector provides services to your controller when the controller is being constructed.

![](https://docs.angularjs.org/img/tutorial/tutorial_05.png)

*