# <h1 id="top" style="font-size:50px">Hook usage</h1>

## I. Use a Column Hook

If you have created your hook and you want to use it, or you just want to reuse a hook, please follow this tutorial.

### I.1 Use the column hook from Aquila

Simply add an object for each new column you want to add to your table, for exemple, we want to show the Hubrise ID in the order table:

```javascript
{
    header : {component_template : `
        <a ng-click="sort.type = \'details.hubriseId\'; sort.reverse = !sort.reverse">
            ID HubRise
            <span ng-show="sort.type == \'details.hubriseId\' && !sort.reverse" class="ico-chevron-down"></span>
            <span ng-show="sort.type == \'details.hubriseId\' && sort.reverse" class="ico-chevron-up"></span>
        </a>`},
    inter : {component_template : `
        <th style="text-align: center">
            <input class="form-control" ng-model="filter['details.hubriseId']" ng-model-options="{debounce: 500}" ng-change="getOrders(1)"/>
        </th>`},
    cell : {component_template: '{{order.details.hubriseId}}'}
}
``` 

It should look like this:
```javascript
OrderServices.service('OrderColumns', function ()
{
    return [
        {
            header : {component_template : `
                <a ng-click="sort.type = \'details.hubriseId\'; sort.reverse = !sort.reverse">
                    ID HubRise
                    <span ng-show="sort.type == \'details.hubriseId\' && !sort.reverse" class="ico-chevron-down"></span>
                    <span ng-show="sort.type == \'details.hubriseId\' && sort.reverse" class="ico-chevron-up"></span>
                </a>`},
            inter : {component_template : `
                <th style="text-align: center">
                    <input class="form-control" ng-model="filter['details.hubriseId']" ng-model-options="{debounce: 500}" ng-change="getOrders(1)"/>
                </th>`},
            cell : {component_template: '{{order.details.hubriseId}}'}
        }
    ];
});
```

> Legend :
>
> - `OrderColumns` is the service that is called to load additionaal columns if filled;
> - `header` is the template of the header (name of the column) that will be loaded on top of the table 
> - `inter` is the template of the filtering part of the header of the table
> - `cell` is the template that vill be load as value cells, contain the value that you want to display


### I.2 Use the column hook from a module

Or, when developping an Aquila module, go to `yourModule/app/yourModule.module.js`, and edit the Aquila service with an AngularJS decorator:
```javascript
angular.module('adminCatagenApp').config(['$provide', function ($provide) {
    $provide.decorator('OrderColumns', [
        '$delegate',
        function myServiceDecorator($delegate) {
            $delegate = $delegate.concat([
                {
                    header : {component_template : `
                        <a ng-click="sort.type = \'details.hubriseId\'; sort.reverse = !sort.reverse">
                            ID HubRise
                            <span ng-show="sort.type == \'details.hubriseId\' && !sort.reverse" class="ico-chevron-down"></span>
                            <span ng-show="sort.type == \'details.hubriseId\' && sort.reverse" class="ico-chevron-up"></span>
                        </a>`},
                    inter : {component_template : `
                        <th style="text-align: center">
                            <input class="form-control" ng-model="filter['details.hubriseId']" ng-model-options="{debounce: 500}" ng-change="getOrders(1)"/>
                        </th>`},
                    cell : {component_template: '{{order.details.hubriseId}}'}
                }
            ]);

            return $delegate;
        }
    ]);
}])
```

> Legend :
>
> - `adminCatagenApp` is the current Aquila app
> - `OrderColumns` is the service that was created in Aquila to add more colmuns
> - `header` is the template of the header (name of the column) that will be loaded on top of the table 
> - `inter` is the template of the filtering part of the header of the table
> - `cell` is the template that vill be load as value cells, contain the value that you want to display
> - `$delegate = $delegate.concat` this is used to ADD and not replace additional columns (`$delegate = $delegate.concat([{...}, {...}])` instead of `$delegate = [{...}, {...}]`)

