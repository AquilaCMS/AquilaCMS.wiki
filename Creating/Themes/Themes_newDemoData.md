<h1 id="top" style="font-size:50px">Demo datas</h1>

# Generate demo datas

After created you theme, you may want to generate demo data !

This can be very useful for new users who wants to use your theme and have some demo datas.

Don't worry Aquila has already created functions to support that:

- a first function is used to generate demoe datas : you just need to access to do a `GET` in `/api/createModelData` (with `admin jwt`)
- a other function is used to implements demo datas from the demoDatas folders to Aquila (this function is already integrated in the backoffice in the tab `Design` > `Themes` > `Theme data`, here the user can choose wich data he wants to import)

## Export demo datas

Here is a small function to place in the backoffice 's console to use the API function (`/api/createModelData`) and generate demo data :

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

If the function succeed, demo data will be accessible in `themes/THEME_NAME/demoDatas/`.

> ⚠️ This function export ALL datas of the database and copy all data in the `/uploads` folder !
>
> We suggest you to check and verify files before giving them to the final user (maybe some files or datas aren't very useful or coherent for the final user)

## Import demo datas

As we said, a function is already implented in Aquila.

You can access to it using in `Design` > `Themes` > `Theme data`, here the user can choose wich data he wants to import
