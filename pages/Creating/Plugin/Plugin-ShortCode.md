# <h1 id="top" style="font-size:50px">Plugin Creation</h1>

---

## I. Add a shortcode

A shortcode is an HTML tag which can be used in any TinyMCE to insert HTML code in pages.

TinyMCE is an interface to create HTML Pages easily, you can find it in the `Static Page` tab of AquilaCMS

### I.1. Create a shortcode

To create a shortcode, you have to edit the file *`initAfter.js`*. Firstly, add this code at the start of your file:

```javascript
const {Shortcodes} = require('../../orm/models');
```

> Legend :
>
> - note the `Shortcodes` which is the model that contains shortcodes functions

After that, you can create properties of your shortcode. In the **`try`** property of the *`module.exports`* function,
add this code:

```javascript
const shortCodes = {
    weight      : 100,
    tag         : 'base-plugin',
    translation : {
        en : {
            description : 'Description of your shortcode.',
            name        : 'Base plugin',
            properties  : [
                {
                    description : 'Choose an attribut',
                    props       : 'ns-attribut',
                    type        : 'list',
                    attributs   : [
                        {
                            description : 'Description of your first attribut',
                            value       : 'first'
                        },
                        {
                            description : 'Description of your second attribute',
                            value       : 'second'
                        }
                    ]
                }
            ]
       }
    }
};
```

> Legend :
>
> - `weight` is used when TinyMCE is sorting ShortCodes. The higher it is, the higher it will be displayed in the shortcode list in TinyMCE editor.
> - `base-plugin` is the tag of your shortcode
> - you can add a 2nd translation by adding another language like it is done for `en` translation
>   *Care that you also need to create the language in your CMS to use it*

In this translation, we can see 3 attributes:

```javascript
en : {
    description : 'Description of your shortcode.',
    name        : 'Base plugin',
    properties  : [
        {
            props       : 'ns-code',
            description : 'Description of your property',
            type        : 'text'
        },
        {
            description : 'Choose an attribut',
            props       : 'ns-attribut',
            type        : 'list',
            attributs   : [
                {
                    description : 'Description of your first attribut',
                    value       : 'first'
                },
                {
                    description : 'Description of your second attribute',
                    value       : 'second'
                }
            ]
        }
    ]
}
```

> Legend :
>
> - `name` of your shortcode
> - `description` explains what your shorcode does
> - `properties` attribute also has 3 attributes :
> >
> > - `props` attribute is the name of the property you want to create
> > - `description` attribute will appear in the shortcode table in TinyMCE
> > - `type` attribute is the type of your property: `text` or `list` :
> >
> > > - If the type is `list`, you need to provide a new attribute
> > > - `attributs` which contains :
> > > - `description` describes what your attribute is
> > > - `value` of your attribute

After the creation of your shortcode here, you need to add this code to implement it in your CMS code.

To do this, add in the *`initAfter.js`* file :

```javascript
try {
    await Shortcodes.updateOne({tag: shortCodes.tag}, {$set: shortCodes}, {upsert: true});
} catch (err) {
    console.error('base-plugin-aquila :', err);
}
```

> Legend :
>
> - `Shortcodes` is the name of the model you added at top of the file
> - `shortCodes` (with little 's') is the `const` you created just above
> - use `shortCodes.tag` attribute to identify the shortCode

Your shortcode is now created !

Here is an example to display it :

``` javascript
<base-plugin ns-code='5' ns-attribut='second'></base-plugin>
```

Now you can go to TinyMCE and check if your ShortCode appears.

### I.2. Delete it

Now, you need to add a function to delete this shortcode at uninstallation of the plugin.

You just need to edit the *`uninit.js`* file at the root of your plugin with this code:

```javascript
const {Shortcodes} = require('../../orm/models');

module.exports = async function (resolve, reject) {
    try {
        await Shortcodes.deleteOne({tag: 'base-plugin'});
        return resolve();
    } catch (error) {
        console.error('base-plugin-aquila : ', error);
        return reject(error);
    }
};
```

> Legend :
>
> - `base-plugin` is the tag of your shortcode
> - `base-plugin-aquila` is the name of your plugin
