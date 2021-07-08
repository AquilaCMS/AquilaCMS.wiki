# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Use a Hook

If you have created your hook and you want to use it, or you just want to reuse an hook, here is the tutorial.

### I.1 Use the hook for mutiple value

A `ng-repeat` is used in the HTML, so we just need to add a value to the variable which is used in the loop.

```javascript
ProductControllers.controller("nsProductGeneral", [
    "$scope", "$filter", "ClientFields", "TheSecondInjection", "SetAttributesV2", "AttributesV2", "$modal", "ProductsV2",
    function ($scope, $filter, ClientFields, TheSecondInjection, SetAttributesV2, AttributesV2, $modal, ProductsV2) {
        //maybe some code of the controller here
        $scope.test = [ ClientFields, TheSecondInjection]; //we add a value to the scope
        //maybe other some code of the controller here
    }]);
```

> Legend :
>
> - We just made a array with two values : the old `ClientsFields` and the new `TheSecondInjection`
> - note two injections : `ClientsFields` and  `TheSecondInjection`, the injection is done twice
> - note that you need to done the edit of `service` of the page just like above