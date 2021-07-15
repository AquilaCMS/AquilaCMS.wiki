# <h1 id="top" style="font-size:50px">Plugin Creation</h1>

---

# I. Bonus : Add a modal

A modal is a pop up made by BootStrap, if you don't want to add it, just go to `IV.`
To use it, we need to add `$modal` in the parameters of the last controller we have made

## I.1. Modal Controller

To create a modal controller, just add a function to activate it (e.g with a `ng-click` or `ng-change`)
In this function, you will had this code :

```javascript
var modalInstance = $modal.open({
                templateUrl: 'app/base-plugin-aquila/views/modal.html',
                controller: 'modalPopUpControl',
                resolve: {
                    modalPopUp: function(){
                        return $scope.value;
                    }
                }
            });
            modalInstance.result.then(function (returnedVar) {
                    //activate when you click on 'close' in the modal
            });
            modalInstance.result.finally(function(){
                //activate after the code above AND when the user leave the modal by clicking on the side (not on 'close')
            });
```

> Legend :
>
> - note the `templateUrl` where your code for the modal is
> - note the `controller` which is the name of the controller for the html
> - we will talk later about the `resolve`

Now we can create the controller below, like this :

```javascript
BaseControllers.controller('modalPopUpControl', [
    "$scope", 'modalPopUp', "$modalInstance",
    function ($scope, modalPopUp, $modalInstance) {
        //code for the modal here
    }]);
```

> Legend :
>
> - note the name of the controller
> - note the parameters : `$modalInstance` and `modalPopUp`

## I.2. Modal HTML page

Now you can make the modal (the popUp) by creating the file *`app/base-plugin-aquila/views/modal.html`*

To create the modal, you need to reuse a predefined structure :

```html
<div class="modal-header">
    <ol class="breadcrumb">
        <li style="font-weight: bold;" translate>base-plugin-aquila.modalTitle</li>
    </ol>
</div>
<div class="modal-body">
<!---your HTML goes here --->
</div>
<div class="modal-footer">
    <button class="btn btn-default" ng-click="modalPopUp.cancel()" translate>product.modal.close</button>
</div>
```

> Legend
>
> - note that you need to create a function to destroy the modal

Destroying the modal :

```javascript
$scope.modalPopUp.cancel = function () {
            obj = {
                //value to return
            };
            $modalInstance.close(obj);
        };
        
$scope.close = function ($event) {
            obj = {
                //value to return
            };
            $modalInstance.close(obj);
        };
```

> Legend :
>
> - the `$scope.close` is when the user doesn't click on `close`
> - you receive obj in the parameter off the callBack in `.then` or `.finally`

## I.3. Linking the modal to the scope

You have now a modal, and a controller with. But if you want informations of the page in the modal, you need to access to the scope of the page.
To do that, we use `resolve`, in the declaration of the modal.

```javascript
 resolve: {
    modalPopUp: function(){
        return $scope.value;
}
```

Now in the controller of the modal, the parameters you put in the controller are use by the `resolve`.
We just need to assignate the `$scope` of the modal to the scope we `resolve`.

```javascript
//here are the code of others controller
//this is the controller of the modal 
BaseControllers.controller('modalPopUpControl', [
    "$scope", 'modalPopUp', "$modalInstance",
    function ($scope, modalPopUp, $modalInstance) {
        $scope.valueInModal = modalPopUp; // the important line here
        //code of the modal goes here
    }]);
```

> Legend :
>
> - you need to add `$scope.valueInModal = modalPopUp;`
