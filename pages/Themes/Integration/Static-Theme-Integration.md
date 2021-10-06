<h1 id="top" style="font-size:50px">Integration</h1>

# Integrate a theme (without Next.js)

To integrate a static theme in AquilaCMS, you juste have to create a `infoTheme.json` file at the root of the theme.

## infoTheme.json file

```js
{
    "type": "normal",
    "expose": "/dist"
}
```

Here the type is "normal" since we don't have any custom processing of the theme start and build.
The "expose" attribute refers to the folder where AquilaCMS should fetch the compiled theme. This folder is usually called "dist" or "public".

Special case :
With Angular, the build go to `dist/my-app`. You can either set `dist/my-app` as a value of `expose` or change the Angular configuration from `"outputPath": "dist/my-app"` to `"outputPath": "dist/"` 

## Build the theme

To create this compiled theme, in the `package.json` file of your theme, you must have a "build" or a "generate" script which you can run with npm or yarn.
If you want to manually run the build, don't forget to do an npm install or a yarn install before.

## Select the theme

The last step is to go to the AquilaCMS backoffice, in the "themes" page, and select your theme. If it does not appear in the list of available themes, please check that it is present in the AquilaCMS "themes" folder or add it from this themes page.