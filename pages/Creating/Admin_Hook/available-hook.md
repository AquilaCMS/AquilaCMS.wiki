# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Available Admin Hooks

To quickly search for a hook, just search for the following expression within your IDE, in `AquilaCMS/backoffice/` :

```javascript
return [];
```

> In most cases, the result is a hook

## II. Available Admin Hooks (backoffice)

Here are some of the results :

- `Aquila-CMS/backoffice/app/attribute/attribute.services.js`

```javascript
AttributeServices.service("AttributesFields", function ()
{
    return [];
});
```

- `AquilaCMS/backoffice/app/client/client.services.js`

```javascript
ClientServices.service('ClientColumns', function ()
{
    return [];
});

ClientServices.service('ClientFields', function ()
{
    return [];
});

ClientServices.service("ClientBlocks", function ()
{
    return [];
});
```

- `AquilaCMS/backoffice/app/config/config.services.js`

```javascript
ConfigsServices.service('EnvBlocks', function () {
    return [];
});
```

- `AquilaCMS/backoffice/app/order/order.services.js`

```javascript
OrderServices.service("OrderFields", function ()
{
    return [];
});

OrderServices.service("OrderRelayPoint", function ()
{
    return [];
});

OrderServices.service("OrderColumns", function ()
{
    return [];
});

OrderServices.service("OrderPackagePopup", function ()
{
    return [];
});
/*
    Used to add things in the return modal also named RAM or 'views/modals/order-rma.html'
    Array of object like :
    {
        component_template: DIRECTIVE_TAG,
        code_shipment: SHIPMENT_NAME,
        default: true
    }
    note that the default true is optional
    it can be useful in you want to use a "multi-shipment" module :)
*/
OrderServices.service("OrderPackageInPopupHook", function () {
    return [];
});
/*
    Used to add things in the return modal also named RAM or 'views/modals/order-rma.html'
    Array of object like :
    {
        component_template: DIRECTIVE_TAG,
        code_shipment: SHIPMENT_NAME,
        default: true
    }
    note that the default true is optional
    it can be useful in you want to use a "multi-shipment" module :)
*/
OrderServices.service("orderReturnHook", function () {
    return [];
});
```

- `AquilaCMS/backoffice/app/product/product.services.js`

```javascript
ProductServices.service('HookProductInfo', function ()
{
    return [];
});
```

- `AquilaCMS/backoffice/app/staticPage/staticPage.services.js`

```javascript
StaticPageServices.service('HookPageInfo', function ()
{
    return [];
});
```

- `AquilaCMS/backoffice/js/services.js`

```javascript
adminCatagenServices.service("MenusList", function ()
{
    return [];
});

adminCatagenServices.service("InvoiceColumns", function ()
{
    return [];
});
```
