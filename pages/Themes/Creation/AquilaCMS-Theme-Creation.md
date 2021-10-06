<h1 id="top" style="font-size:50px">AquilaCMS Theme Creation (with Next.js)</h1>

# Create a new theme

To start a new theme, you will need to have routes ! In the `default_theme` folder, there is a file named `routes.js`, this file creates all routes of the FrontEnd !

Each route is declared with a line :

```js
const nextRoutes = require('next-routes');

const routes = nextRoutes();

routes
    .add({ name: 'cart', pattern: '/:lang([a-z]{2})?/cart', page: 'cart' })
    //.. other routes

module.exports = routes;
```

> Lengend :
>
> - as you can see, the pattern represents the URL of the browser, you can declare a pattern to match the URL
> - in this example, we use the `lang` parameter to create a multilingual website
> - the `page` attribute is the corresponding file for this pattern, in this example, the file `cart.js` will be used

## Example

Try to add this line in the `routes.js` file :

```js
    .add({ name: 'test', pattern: '/:lang([a-z]{2})?/test', page: 'test' })
```

> Legend :
>
> - ⚠️ you need to put this line before the line `staticI18n`
> - the file `test.js` will be used !

Then create the `test.js` file :

```js
import React from 'react';
import {
    NSContext, getLangPrefix
} from 'aqlrc';
import Head from 'next/head';
import Layout from 'components/Layout';
import { withI18next } from 'lib/withI18n';

class PageTest extends React.Component {

    constructor(props) {
        super(props);
        this.state = {};
    }

    onLangChange = async (lang) => {
        window.location.pathname = `${await getLangPrefix(lang)}/test`;
    }

    // Uncomment this lines for restrict access to authenticated user
    // static getInitialProps = async function (ctx) {        
    //     return {
    //         userRequired : { url: '/login', route: 'auth' }
    //     };
    // };
    
    render() {
        const {
            oCmsHeader, oCmsFooter
        } = this.props;
        return (
            <NSContext.Provider value={{ props: this.props, state: this.state, onLangChange: (l) => this.onLangChange(l) }}>
                <Layout header={oCmsHeader.content} footer={oCmsFooter.content}>
                    <Head>
                        <title>titre test</title>
                        <meta property="og:type" content="website" />
                    </Head>
                    <div className="main">
                        <div className="shell">
                            Hey this is the test page !
                        </div>
                    </div>
                </Layout>
            </NSContext.Provider>
        );
    }
}

export default withI18next(['common'])(PageTest);
```

> Legend :
>
> - place this code in `default_theme/pages/test.js`

Now, start Aquila and go to the page `/test`, you will see the text `Hey this is the test page !`. It's working !
