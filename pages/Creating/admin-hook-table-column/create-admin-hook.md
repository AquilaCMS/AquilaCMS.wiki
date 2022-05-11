# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Create an admin hook

After having created your decorator, you can now use it.
If you want to use a decorator that is already created, you can go to step `II.`

### I.1. Setting up the service of the decorator

We will add for exemple a new  column to the mail table, go to the `services.js` of the page you want to change, and then add this code (in this example we are going to modify the Orders page) :

```javascript
OrderServices.service("OrderColumns", function ()
{
    return [];
});
```

> Legend :
>
> - the keyword `OrderColumns` needs to be the as same as in the decorator
> - `OrderServices` is the name of the controller of the order page

You have added a service, now you need to :

- Add some code in the controller of the page you want to change
- Create the HTML code of the page

### I.2 Setting up the injection in the controller of the page

Now, go to the `controller` of the page to inject the decorator.
Here, the controller is `OrderControllers`, so we need to edit the file *`AquilaCMS/backoffice/app/order/order.controllers.js`*

Then we add the injection in the scope, e. g :

```javascript
OrderControllers.controller("OrderListCtrl", [
    "$scope", "$filter", "OrderColumns",
    function ($scope, $filter, OrderColumns) {
        //maybe some code of the controller here
        $scope.columns = OrderColumns; //we add a value to the scope
        //maybe other some code of the controller here
    }]);
```

> Legend :
>
> - Note the `OrderColumns` in the parameters of the controller, also note that it is there twice (in the parameters of the function)

## I.3 Setting up the injection in the HTML page

You have now added an element to the scope. So, you need to use it in the HTML code of the page:

- Add column header:

```HTML
<th style="text-align: center" ng-repeat="column in columns" bind-html-compile="column.header.component_template"></th>
```

- Add column header filter:

```HTML
<th style="text-align: center" ng-repeat="column in columns" bind-html-compile="column.inter.component_template"></th>
```

- Add column value:

```HTML
<td ng-repeat="column in columns" bind-html-compile="column.cell.component_template"></td>
```

> Legend :
>
> - `ng-repeat` is just a loop (it is useful when you have multiple elements)
> - `bind-html-compile` takes in the `component_template` of each parts (header, inter and cell) of the `column` element (used in the loop)
> - `bind-html-compile` takes in HTML parameters, compiles them and then displays them
> - Note that `component_template` has the same attribute name as our directive

## II. Use admin column Hook

[Use admin column Hook](/Creating/admin-hook-table-column/use-hook.md#top)
