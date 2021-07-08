# <h1 id="top" style="font-size:50px">Cypress</h1>

## What is Cypress

Cypress is a end to end Framework.

Cypress can tests any website with an instruction file.
If there a many instructions files in a folder, Cypress can test them all.

## The config file : `cypress.json`

`cypress.json` is the config file of Cypress. Let'see two options

```json
{
    "baseUrl": "https://demsur.aquila-cms.com/",
    "integrationFolder": "tests/folderOfTestsScripts",
}
```

> Lengend :
>
> - `baseUrl` is the website that Cypress test
> - `integrationFolder` is the folder where Cypress checks for instructions files

## Instructions

All Cypress commands starts with `cy.`

## Basics Instructions

One easy command is :

```javascript
cy.get('div > button').click({ force: true });
```

> Lengend :
>
> - The argument of the `cy.get()` function is a selector exactly like `document.querySelectorAll()` or [CSS Selector](https://www.w3schools.com/cssref/css_selectors.asp)
> - The child function `.click()` mean to click on the element
> - The argument of `.click()` is an object `{ force: true }`, it's indicate to click whatever there is an element over the selected element (it's very useful)

You can also check the docs [here](https://docs.cypress.io/)

### Customs function

In Cypress we can create custom function like this :

```javascript
Cypress.Commands.add("clickButton", (label) => {
    cy.get("button").contains(label).click({ force: true });
});
```

And use it like this :

```javascript
cy.clickButton(label);
```

If you want to create a separate file with all your function, you can do it and then import the file with

```javascript
import nameOfFile.js
```

But there is an other solution to do that : use the `cypress.json` file with this options :

```json
{
    "supportFile": "link/To/YourFile.js"
}
```

## Use Cypress

Add to the package.json :

```json
{
  "scripts": {
    "start": "cypress open",
    "cy:run": "cypress run"
  },
}
```

After that, just do

```sh
npm run start
```

To run all tests, just run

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
> - Note with `--silent` we don't have error msg from `npm`
> - Note the `\` on Windows !
