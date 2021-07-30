# <h1 id="top" style="font-size:50px">Cypress</h1>

## What is Cypress

Cypress is a end to end Framework.

Cypress can test any website with an instruction file.
If there are multiple instruction files in a folder, Cypress can test them all.

## The config file : `cypress.json`

`cypress.json` is the config file of Cypress. Let's see the two options

```json
{
    "baseUrl": "https://demsur.aquila-cms.com/",
    "integrationFolder": "tests/folderOfTestsScripts",
}
```

> Legend :
>
> - `baseUrl` is the website that Cypress runs the tests on
> - `integrationFolder` is the folder where Cypress checks for instruction files

## Instructions

All Cypress commands start with `cy.`

## Basics Instructions

One easy command is :

```javascript
cy.get('div > button').click({ force: true });
```

> Lengend :
>
> - The argument of the `cy.get()` function is a selector exactly like `document.querySelectorAll()` or [CSS Selector](https://www.w3schools.com/cssref/css_selectors.asp)
> - The child function `.click()` allows it to click on an element
> - The argument of `.click()` is an object `{ force: true }`, it indicates the function to click whatever is on top of the selected element (it's very useful)

You can also check the docs [here](https://docs.cypress.io/)

### Customs function

In Cypress, we can create custom function like this :

```javascript
Cypress.Commands.add("clickButton", (label) => {
    cy.get("button").contains(label).click({ force: true });
});
```

And use it like this :

```javascript
cy.clickButton(label);
```

If you want to create a separate file with all of your functions, do it and then import the file with :

```javascript
import nameOfFile.js
```

But there is another solution for that : use the `cypress.json` file with these options :

```json
{
    "supportFile": "link/To/YourFile.js"
}
```

## Use Cypress

Add the following to `package.json` :

```json
{
  "scripts": {
    "start": "cypress open",
    "cy:run": "cypress run"
  },
}
```

After that, execute the following code :

```sh
npm run start
```

To run every test, just use :

```sh
npm run cy:run
```

To run one instruction file :

```sh
# on windows
npm run cy:run -- --spec "tests\\folderOfTestsScripts\\commands.js"

# on linux
npm run cy:run -- --spec "tests/folderOfTestsScripts/commands.js"

# silent npm with linux
npm run --silent cy:run -- --spec "tests/folderOfTestsScripts/commands.js"
```

> Legend :
>
> - Note with `--silent`, there are no error messages from `npm`
> - Note the `\` on Windows !
