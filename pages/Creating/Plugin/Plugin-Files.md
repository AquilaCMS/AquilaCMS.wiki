<h1 id="top" style="font-size:50px">Plugin Files</h1>

<sup>*Author : Nans / n4n5*</sup>

---

# Files

- After downloading the `base-plugin-aquila` [here](https://github.com/AquilaCMS/base-plugin-aquila), you can see the following files :

```text
/base-plugin-aquila
├── /app
│   ├── /views
│   │   └── base-plugin-config.html
│   ├── base-plugin-aquila.controllers.js
│   ├── base-plugin-aquila.module.js
│   ├── base-plugin-aquila.routes.js
│   └── base-plugin-aquila.services.js
├── /routes
│   └── base-plugin-aquila.js
├── /services
│   └── baseServices.js
├── info.json
├── initAfter.js
├── init.js
└── uninit.js
```

- All these files will be useful for the development of the plugin

## Files used by the Backoffice

All files in the `/app` folder are used by AngularJS in the backoffice.

The `/app` folder will be duplicated in the `/backoffice/app/NAME_OF_MODULE/` folder of Aquila.

When you want to modify a file this directory (in the backoffice), you **don't need** to restart Aquila.

## Files used by the API

`/routes` and `/services` folders are used by NodeJS for the API.

These files are not duplicated, they are accessible at :

- `/modules/NAME_OF_MODULE/routes` for routes
- `/modules/NAME_OF_MODULE/services` for services

After modifying them, you **need** to restart Aquila.

## Files used by AquilaCMS

These files :

- `init.js`
- `initAfter.js`
- `uninit.js`

They are used by AquilaCMS when you start it.

First, Aquila evaluates `init.js`. Then it inits ORM models (for database) and it evaluates `initAfter.js`.

Functions which use ORM models can't be used in `init.js`, you _**need**_ to put them in the `initAfter.js` file.

The `uninit.js` is used when you delete a module.

## Informations on the info.json

Raw example :

```json
{
    "info": {
        "name": "base-plugin-aquila",
        "description": "base plugin",
        "version": "1.0.3",
        "loadApp": true,
        "url": "base-plugin-aquila",
        "loadTranslationBack": true,
        "files": [],
        "packageDependencies": {
            "theme": {},
            "api": {}
        },
        "pluginDependencies": []
    }
}
```

> Legend :
>
> - The `name` is the name of the plugin
> - The `description` is used in the plugin list of Aquila
> - The `version` is the current version of the plugin
> - The `loadApp` enables plugin to be loaded in admin web interface
> - The `url` is the path in the url to access the module
> - The `loadTranslationBack` specifies if you want to copy the translation to be used in the admin web interface
> - The `loadTranslationFront` specifies if you want to copy the translation to be used in the theme
> - The `restart` attribute specifies if Aquila needs to restart after the installation (`"restart" : "true"`)
> - The `packageDependencies` specifies for the theme and the api, which npm packages you want to install
> - The `pluginDependencies` specifies a list of plugin names that are mandatory for this plugin to operate
> - The `cronNames` specifies a list of all cron names
> - The `component_template_front` specifies the name to be used in pages or in CMS blocks
> - [deprecated] The `type` specifies to which type of hooks in the theme the module will auto attach (String, only ifnyou hacve 1 front component, ex: "validate-cart-btn")
> - The `types` specifies for each component its type of hook in the theme where it will auto attach (array, for multiple front component, ex: [{component: "ModulePayment.js", type: "payment-method"}, {component: "ModuleValidateCartButton.js", type: "validate-cart-btn"}])
