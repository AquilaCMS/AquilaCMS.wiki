# <h1 id="top" style="font-size:50px">Hook Utilization</h1>

## I. Inject code

To add new HTML's line using our hook, we are going to build our method seen in the `create hook` section.

First, let's get the data of our $scope.

```javascript
angular.module("adminCatagenApp").directive("hookTest",["$compile", function($compile){
    return {
        scope: {
            data: '='
        },
        ...
    }
}])
```

We can now use our scope freely, which is useful to create a link (The link function is responsible for registering DOM listeners as well as updating the DOM) and watch our scope. By doing that, we assure that each time the scope is modified, it will call that function.

```javascript
angular.module("adminCatagenApp").directive("hookTest",["$compile", function($compile){
    return {
      scope: {
        data: '='
      },
      link: function (scope, iElement, iAttrs) {
          scope.$watch(function (scp) {
          return scp.data
        }, function() {
            var element = angular.element(`  
                <p> This is a test </p>
            `);
            
            iElement.prepend(element);

            $compile(element.contents())(scope)
        })
      }
    }
}])
```

> Legend :
>
> - angular.element() : Use to wraps a raw DOM element or HTML string as a jQuery.
>
> - iElement.prepend  : Add the template to the div calling the directive. (append add at the end of a file, prepend at the beginning).
>
> - $compile          : Compiles an HTML string or DOM into a template and produces a template function, which can then be used to link scope and the template together.
