# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Create an admin hook

After having created your decorator, you can now use it.
If you want to use a decorator that is already created, you can go to step `II.`

### I.1. Setting up the service of the decorator

Go to the `services.js` of the page you want to change, and then add this code (in this example we are going to modify the Products page) :

```javascript
ProductServices.service('ClientFields', function ()
{
    return [];
});
```

> Legend :
>
> - the keyword `ClientFields` needs to be the as same as in the decorator
> - `ProductServices` is the name of the controller of the product page

You have added a service, now you need to :

- Add some code in the controller of the page you want to change
- Create the HTML code of the page

### I.2 Setting up the injection in the controller of the page

Now, go to the `controller` of the page to inject the decorator.
Here, the controller is `ProductControllers`, so we need to edit the file *`AquilaCMS/backoffice/app/product/product.controllers.js`*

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
> - Note the `ClientFields` in the parameters of the controller, also note that it is there twice (in the parameters of the function)

## I.3 Setting up the injection in the HTML page

You have now added an element to the scope. So, you need to use it in the HTML code of the page:

```HTML
<span bind-html-compile="t.component_template" ng-repeat="t in test"></span>
```

> Legend :
>
> - `ng-repeat` is just a loop (it is useful when you have multiple elements)
> - `bind-html-compile` takes in the `component_template` of the element `t` (used in the loop)
> - `bind-html-compile` takes in HTML parameters, compiles them and then displays them
> - Note that `component_template` has the same attribute name as our directive

## II. Use admin Hook

[Use admin Hook](/Creating/Admin_Hook/use_hook.md#top)
