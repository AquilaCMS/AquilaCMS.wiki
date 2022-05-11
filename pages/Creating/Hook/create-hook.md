# <h1 id="top" style="font-size:50px">Hook Creation</h1>

## I. Declare a Hook in html file

The first thing to do is to think is to declare your hook in an HTML file. Each time the code is gonna load your page, it will call a function link with that hook (We will see how to build this method).

`/views/fileTest.html`

```html
<ns-box data-title="  " title-icon="fa fa-language fa-lg">
    <div hook-test data="">
        <p> There is some code in the middle </p>
    </div>
</ns-box>
```

> Legend :
>
> `data=""` from there you can add datas as an argument values. They will be send to the backoffice

## II. Link, a hook in the backoffice

Now that our hook is ready to be call, we have to defined where is it going to be called. Let's imagine that you want to inject a little paragraph into the HTML `fileTest.html`

Let's take a look at the `fileTest.module.js`

```javascript
angular.module("adminCatagenApp").directive("hookTest",["$compile", function($compile){
    return {
      // It will be some code here to
    }
  }])

```

> Legend :
>
> Note the angular.module("adminCatagenApp") to link your module to the declaration of the html (write in the `backoffice\view\ejs`).

We have a new directive with the name of our hook as first argument. Also, we will use the module compile to reload our components when we will be done.
That done, you can write everything you want into the return { ... } and it will be done when you load the html.
