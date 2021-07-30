<h1 id="top" style="font-size:50px">Demo datas</h1>

# Generate demo datas

After creating your theme, you may want to generate demo data.

This can be very useful for new users who want to use your theme and have some demo data.

Don't worry, Aquila has already created functions to support that:

- a first function is used to generate demo data : to access it, just send a `GET` request to `/api/createModelData` (with `admin jwt`)
- a second function is used to implement demo data from the demoDatas folders to Aquila (this function is already integrated in the backoffice in the tab `Design` > `Themes` > `Theme data`, here the user can choose which data he wants to import)

## Export demo datas

Here is a small function to place in the backoffice's console to use the API function (`/api/createModelData`) and generate demo data :

```javascript
fetch(`${window.location.origin}/api/createModelData`, {
    method: 'get', 
    headers: new Headers({
        'Authorization': localStorage.getItem("jwtAdmin"),
    })
}).then(function(response){
    console.log("OK");
}).catch(function(error){
    console.log("KO");
    console.error(error);
});
```

> Legend :
>
> - To use it :
> >
> > - copy the script
> > - go to the Aquila BackOffice
> > - open developers tools
> > - go to `console`
> > - paste the script
> > - press `Enter`
> > - wait for the `OK`

If the function succeeds, demo data will be accessible in `themes/THEME_NAME/demoDatas/`.

> ⚠️ This function exports ALL data out of the database and copies all data in the `/uploads` folder !
>
> We higly recommend you check and verify files before giving them to the final user (maybe some data or files aren't very useful or coherent for the final user)

## Import demo data

As we said, a function is already implented in Aquila.

You can access to it using in `Design` > `Themes` > `Theme data`, here the user can choose wich data he wants to import
