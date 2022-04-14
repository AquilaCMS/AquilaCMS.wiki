# <h1 id="top" style="font-size:50px">Table Column Hook Creation</h1>


Those hooks are used to add colmuns to angularjs datatable

## II. Available Admin Table Columns Hooks (backoffice)

Here are some of the available hooks :

- `AquilaCMS/backoffice/app/client/client.services.js`

```javascript
ClientServices.service('ClientColumns', function ()
{
    return [];
});
```
- `AquilaCMS/backoffice/app/order/order.services.js`

```javascript

OrderServices.service("OrderColumns", function ()
{
    return [];
});
``` 

- `AquilaCMS/backoffice/app/product/product.services.js`

```javascript

ProductServices.service("ProductColumns", function () {
    return [ ... ];
});
``` 

- `AquilaCMS/backoffice/js/services.js`

```javascript

adminCatagenServices.service("InvoiceColumns", function ()
{
    return [];
});
```
