<h1 id="top" style="font-size:50px">Plugin Translations</h1>

# I. Translations

Translations are very useful to increases the popularity of your plugin.

First of all, we need to indicate if we use translations. To do that, we edit the `info.json` file of the plugin :

```json
{
    "info": {
        ...
        "loadTranslationBack": true,
        "loadTranslationFront": true,
    }
}
```

> Legend :
>
> - add the line `"loadTranslationBack": true,` to activate translations for the **back**
> - add the line `"loadTranslationFront": true,` to activate translations for the **front**

# I.A. Back translations

First you need to set in the `infos.json` the parameters `loadTranslationBack` to `true` :

```json
{
    "info": {
        ...
        "loadTranslationBack": true,
    }
}
```

Then you need to creates translations in specials directories :

```text
/base-plugin-aquila
├── /translations  
│   └── /back
│       └── /fr
│       │   └── base-plugin-aquila.json
│       └── /en
│           └── base-plugin-aquila.json
└── ...
```

> Legend :
>
> - Note the name of the directory `back`
> - The folder `fr` is for the french language
> - The folder `en` is for the english language
> - Note that you can add more language, you just need the correct code

**At the installation, thses files will be copied in `backoffice/assets/translations/modules/MODULE_NAME/`**

In `.json` files you created you need to add the transaltions like this :

> `/en/base-plugin-aquila.json` :

```json
{
    "configPage": {
        "thingToTranslate": "English translation here",
        "thingToTranslate2" : "Sencond english translations"
    },
    "oneTranlation": "Hello",
}
```

> `/fr/base-plugin-aquila.json` :

```json
{
    "configPage": {
        "thingToTranslate": "Traduction française ici",
        "thingToTranslate2" : "Deuxième raduction française"
    },
    "oneTranlation": "Bonjour",
}
```

Finally, you just have to put a new tag in your HTML code with the translation , examples :

```HTML
<label translate>base-plugin-aquila.configPage.thingToTranslate</label>
<label translate>base-plugin-aquila.oneTranlation</label>
```

This will be changed in the backoffice by :

> With the `fr` lang :

```HTML
<label>Traduction française ici</label>
<label>Bonjour</label>
```

> With the `en` lang :

```HTML
<label>English translation here</label>
<label>Hello</label>
```

---

# I.B. Front translations

First you need to set in the `infos.json` the parameters `loadTranslationFront` to `true` :

```json
{
    "info": {
        ...
        "loadTranslationFront": true,
    }
}
```

Then you need to creates translations in specials directories :

```text
/base-plugin-aquila
├── /translations
│   └── /front
│       └── /fr
│       │   └── base-plugin-aquila.json
│       └── /en
│           └── base-plugin-aquila.json
└── ...
```

> Legend :
>
> - Note the name of the directory `front`
> - The folder `fr` is for the french language
> - The folder `en` is for the english language
> - Note that you can add more language, you just need the correct code

**At the installation, thses files will be copied in `themes/CORRECT_THEME/assets/CODE_LANG/modules/MODULE_NAME/`**

In `.json` files you created you need to add the transaltions like this :

> `/en/base-plugin-aquila.json` :

```json
{
    "configPage": {
        "thingToTranslate": "English translation here",
        "thingToTranslate2" : "Sencond english translations"
    },
    "oneTranlation": "Hello",
}
```

> `/fr/base-plugin-aquila.json` :

```json
{
    "configPage": {
        "thingToTranslate": "Traduction française ici",
        "thingToTranslate2" : "Deuxième raduction française"
    },
    "oneTranlation": "Bonjour",
}
```

Finally, you just have to put a new tag in your HTML code with the translation , examples :

```javascript
const { t } = this.props;
NSToast.error(t('oneTranlation'));
```

It will show a toast with `Hello` if it's in english
