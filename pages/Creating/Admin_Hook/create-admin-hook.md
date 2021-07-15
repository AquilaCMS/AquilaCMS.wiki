# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Create an admin hook

After we have created our decorator, we can now use it.
If you want to use a decorator that is already created, you can go to step `II.`

### I.1. Setting up the service of the decorator

We need to go the `services.js` of the page we want to change, then, to add this code (in this example we are going to modify the Products page) :

```javascript
ProductServices.service('ClientFields', function ()
{
    return [];
});
```

> Legend :
>
> - the keyword `ClientFields` need to be as same as in the decorator
> - `ProductServices` is the name of the controller of the product page

We have added the service, now we need to :

- add some code in the controller of the page we want to change
- the HTML code of the page

### I.2 Setting up the injection in the controller of the page

Now we go to the `controller` of the page to inject the decorator.
Here the controller is `ProductControllers` so we need to edit the file *`AquilaCMS/backoffice/app/product/product.controllers.js`*

Then we add the injection in the scope, e. g :

```javascript
ProductControllers.controller("nsProductGeneral", [
    "$scope", "$filter", "ClientFields", "SetAttributesV2", "AttributesV2", "$modal", "ProductsV2",
    function ($scope, $filter, ClientFields, SetAttributesV2, AttributesV2, $modal, ProductsV2) {
        //maybe some code of the controller here
        $scope.test = ClientFields; //we add a value to the scope
        //maybe other some code of the controller here
    }]);
```

> Legend :
>
> - note the `ClientFields` in the parameters of the controller, note also that it is there twice (in the parameters of the function)

## I.3 Setting up the injection in the HTML page

We have now added element to the scope. So, we need to used it in the HTML code of the page:

```HTML
<span bind-html-compile="t.component_template" ng-repeat="t in test"></span>
```

> Legend :
>
> - the `ng-repeat` is just a loop (it is useful when you have multiple element)
> - the `bind-html-compile` take in parameters the `componant_template` of the element `t` (used in the loop)
> - the `bind-html-compile` take HTML in parameters, compile it and then display it
> - note that `componant_template` is the same attribute name of our directive

## II. Use admin Hook

[Use admin Hook](/Creating/Admin_Hook/use_hook.md#top)
