# <h1 style="font-size:50px">Configuration</h1>

## Configuring your IDE

Edit the *`AquilaCMS/config/env.json`* file :

```json
{
    "NameOfTheConfig": {
        "jwt": {                                            // passport jwt options
            "secret": "abcdefghijklmnopqrstuvwxyz",         // Secret key to encode password on connection
            "options": {                                    // passport.authenticate options
                "session": true
            }
        },
        "db": "mongodb://localhost:27017/Aquila",           // connection string to the database
        "encryption": {
            "method": "aes128",
            "password": ""
        },
        "ssl": {                                            // Activate the SSL/TLS
            "active": false,
            "key": "",
            "cert": ""
        },
        "logs": {
            "type": {                                       // enable winston transports
                "console": true,
                "file": false
            },
            "http": false,                                  // enable morgan logger
            "override": false                               // override default Console with winston logger
        },
        "devMode": {                                        // Activate the devMode
            "mailTo": "aDevelopmentEmail@domain.com",
            "compile": true,
            "active": true,
            "wkhtmltopdf_debug": true                       // Activate log of wkhtmltoPDF
        }
    }
}
```

> Legend :
>
> - `"jwt"`
>
> > - `"secret"` auto generated token to sign the jwt token
> > - `"config"` see [interface AuthenticateOptions](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/passport/index.d.ts#L44) for more options
> >
> > > - `"session"` toggle save login state in session
>
> - `"db"` connection string to database, you can see the format [here](https://docs.mongodb.com/manual/reference/connection-string/)
>
> - `"encryption"`
> >
> > - `"method"` accessible from **`crypto.getCiphers()`**
> > - `"password"`
>
> - `"ssl"`
>
> > - `"active"` toggle the SSL/TLS
> > - `"key"` key location
> > - `"cert"` certificate location
>
> - `"logs"`
> >
> > - `"type"`
> > >
> > > - `"console"` toggle output winston logs to console
> > > - `"file"` toggle writting logs to file
> >
> > - `"http"` toggle morgan logger
> > - `"override"` toggle winston logger over Console
>
> - `"devMode"`
> >
> > - `"mailTo"` the email where all the mails will be sent
> > - `"compile"` a boolean to indicate if you want to compile the front
> > - `"active"` activate or deactivate the devMode option
> > - `"wkhtmltopdf_debug"` activate log of wkhtmltoPDF

## Environment variables

You can define two environment variables inside AquilaCMS.

- NODE_ENV : you should only limit values to 'production', 'development' or 'test' ([See 'Non standard node env'](https://github.com/vercel/next.js/blob/canary/errors/non-standard-node-env.md))
- AQUILA_ENV : define the environment values in config/env.json to be loaded

To setup these variables, you can either set them directly inside your terminal, or use a .env file at the root of AquilaCMS.
By default, we assume the NODE_ENV to be production and the AQUILA_ENV to be aquila.

For linux users :

```sh
export NODE_ENV="production"
export AQUILA_ENV="aquila"
```

For Windows users :

```sh
set NODE_ENV="production"
set AQUILA_ENV="aquila"

$Env:NODE_ENV = "production"
$Env:AQUILA_ENV = "aquila"
```
