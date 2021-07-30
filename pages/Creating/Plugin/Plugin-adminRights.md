# <h1 id="top" style="font-size:50px">Plugin Creation</h1>

---

## I. Add admin right

This feature will prevent unallowed administrators from accessing pages.

### I.1. Create a shortcode

To create an admin right, you need to edit the *`initAfter.js`* file. Firstly, add this code at the start of the file :

```javascript
const servicesAdminRights = require('../../services/adminRights');
```

After that, create the properties of your shortcode. In the **`try`** property of the *`module.exports`* function,
add this code :

```javascript
const result = await servicesAdminRights.getAdminRights({filter: {code: 'testRight'}, limit: 1})

if(result.count === 0) {
    await servicesAdminRights.addAdminRight({code: 'testRight', translate: {fr: {name: 'droit de test'}}})
}
```

> Legend :
>
> - `translate` property can include any lang code that you need, each lang code has a `{name: 'xxxxx'}` where `xxxxx` is the translated name corresponding to the translation code

### I.2. Restrict page

To prevent someone from accessing a page, add this to your AngularJS route declaration :

```javascript
$routeProvider
    .when('/list', {
        templateUrl: 'app/views/list.html',
        controller: 'Ctrl',
        resolve: {
            loggedin: checkLoggedin,
            checkAccess: checkAccess('xxxxx')  // <-- You need to add this line
        }
    })
```

> Legend :
>
> - `xxxxx` string in the `checkAccess` function corresponds to the right `code`

### I.2. Allow / deny access

To allow or deny access to a ressource in the backoffice, navigate through `Configuration` > `Administrators` where you can check or uncheck rights.
