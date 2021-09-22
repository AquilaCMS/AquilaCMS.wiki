<h1 id="top" style="font-size:50px">Plugin Useful</h1>

# Some useful informations here

## Backoffice Toast

In the front, if you want to create Toast, you can use `toastService` :

- To use `toastService`, you need to add the injection in the controller :

```javascript
BaseControllers.controller('BasePluginController', ['$scope', '$location', '$q', 'toastService',
    function ($scope, $location, $q, toastService) {
      //here your code
    }
]);
```

> Legend :
>
> - Note that you need to put the word `toastService` twice to avoid mistakes during minification

- ``toastService.toast`` displays a pop-up with a background color which depends on the first argument (red if it's `danger` and green if it's `success`)

---

## Front Toast

In the front if you want to create Toast, you can use `NSToast` :

- To use `NSToast`, you need to import it form `aqlrc` :

```javascript
import {NSToast, getAPIUrl} from 'aqlrc';
```

- To use it in a function, you can just use :

```javascript
NSToast.error('An error toast here');
NSToast.error('assetname:translatename'); // Use translation with assets
```

- `NSToast.success` displays a pop-up with a `green` background color

- `NSToast.error` displays a pop-up with a `red` background color

- `assetname:translatename` : `assetname` is a json file in `/assets/i18n/:lang/` and `translatename` is the key of translation. Don't forget to add the new asset in the namespaces array in `/lib/loadAssets.js`.

---

## Script to use during development

Here is a little bash script to use during development, it copies files from AquilaCMS to your modules

```sh
moduleNames=(
    "NAME_OF_YOUR_MODULE",
    "OTHER NAME"
)

pathToAquila="/c/Users/Nextsourcia/Documents/Aquila-CMS/AquilaCMS/"
pathToPlugin="/c/Users/Nextsourcia/Documents/Modules/"

for moduleName in "${moduleNames[@]}"; do
    pathToActualPlugin="${pathToPlugin}${moduleName}/"
    cp -r "${pathToAquila}backoffice/app/${moduleName}/." "${pathToActualPlugin}app/"
    cp -r "${pathToAquila}modules/${moduleName}/services/." "${pathToActualPlugin}services/"
    cp -r "${pathToAquila}modules/${moduleName}/routes/." "${pathToActualPlugin}routes/"
    cp -r "${pathToAquila}modules/${moduleName}/initAfter.js" "${pathToActualPlugin}initAfter.js"
    cp -r "${pathToAquila}modules/${moduleName}/init.js" "${pathToActualPlugin}init.js"
    cp -r "${pathToAquila}modules/${moduleName}/uninit.js" "${pathToActualPlugin}uninit.js"
    cp -r "${pathToAquila}modules/${moduleName}/README.md" "${pathToActualPlugin}README.md"
    cp -r "${pathToAquila}backoffice/assets/translations/modules/${moduleName}/." "${pathToActualPlugin}/translations/back/"
    echo "${moduleName} -> files copied"
done
```

> Legend :
>
> - Change `moduleNames` with names of modules
> - Change `pathToAquila` with the correct path
> - Change `pathToPlugin` with the correct path

You can run it with :

```sh
bash files-copy.sh
```
