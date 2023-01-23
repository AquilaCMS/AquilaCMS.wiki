# <h1 id="top" style="font-size:50px">Events and Hooks</h1>

## I. Get events and Hooks in Aquila

In Aquila there are two types of possible events :

- AquilaEvent
- Load of a module function

### I.1 AquilaEvent

### Catch an event

Some events are emitted in Schema, you can search for them with `aquilaEvents.emit`

```js
const aquilaEvents   = require('/utils/aquilaEvents'); // change to correct link

aquilaEvents.on('aSuperEvent', (params) => {
    // do what you want :D
    return configToCheck; // return something or not
});
```

### Create an event

```js
const aquilaEvents   = require('../../../utils/aquilaEvents'); // change to correct link

aquilaEvents.emit('myNewSuperEvent', dataToGive);
```

### I.2 Load of a module function

If you want to add a function which will be used at some point in Aquila, you can use the `global.aquila.moduleExtend` object

To do this, in your `init.js` :

```js
const {info} = require('./info.json');

module.exports = function () {
    global.aquila.moduleExtend.functionNameIChoose = {
            module   : info.name,
            function : async (params) => {
                // do your function
            }
        };
    }
}
```

Your function will be used when `modulesLoadFunctions('functionNameIChoose'...)` is called, for example :

```js
const utilsModules = require('../utils/modules'); // change to correct link

await utilsModules.modulesLoadFunctions('functionNameIChoose', {params}, () => {
       // function to do if no functionName
});
```

> Legend :
>
> - `modulesLoadFunctions` comportement is simple :
>   - If there is a function in `global.aquila.moduleExtend.functionNameIChoose.function`
>   - If there isn't a function in `global.aquila.moduleExtend.functionNameIChoose.function`, the callBack (the third parameter) will be activated (if it exists)
