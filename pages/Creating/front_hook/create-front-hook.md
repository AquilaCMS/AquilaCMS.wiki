# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Create a Front Hook

- To add a hook to a page, simply add this code in your JSX where you want a module to be hooked :

```javascript
{ listModulePage('hookName', props) }
```

> Legend :
>
> - ` 'hookName' ` is the name of your hook
> - ` props ` is an object (default: ` {} `) containing the props that you want to pass to your hooked modules

- Add ` type ` key and value to your module `infos.json` file, the value is the name you want to give to your front hook (ex: `'hookName'`)
