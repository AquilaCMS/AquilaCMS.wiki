<h1 id="top" style="font-size:50px">Installation</h1>

# Server configuration

To install the latest AquilaCMS, you need :

- `node.js 12.19.0+` (tested in v12.22.1)
- `mongoDB 4.2.5+`
- `yarn 1.22.4+` package manager

## System packages

- You must verify that you have these packages installed on your OS :

```bash
g++ gcc libgcc libstdc++ linux-headers make python libtool automake autoconf nasm wkhtmltopdf vips vips-dev libjpeg-turbo libjpeg-turbo-dev
```

- You will probably have to download:

  - `wkhtmltopdf` : [https://wkhtmltopdf.org/downloads.html](https://wkhtmltopdf.org/downloads.html)
  - `libvips` : [https://github.com/libvips/libvips/releases](https://github.com/libvips/libvips/releases) (beware of 32 or 64 bits versions)

> They need to be in the `PATH` variable

## Installation

> ### ⚠️Warning : there is not MongoDB in AquilaCMS image
>
> See the file [MongoDB connection](https://doc.aquila-cms.com/#/Other/installation/mongodb-connection) for more information

You can download the source code from GitHub and run the following command-line (not 'Windows cmd') to launch the installer.

- With npm :

```sh
yarn install
npm start
```

- With pm2 :

```sh
yarn install
cp ecosystem.config.example.js ecosystem.config.js
npm run start:pm2
```

- With docker :

```sh
docker run -p 127.0.0.1:3010:3010/tcp --name aquila aquilacms/aquilacms
```

At the first launch, there is an installation page. It allows you to create an `env.json` file in the config folder.

You can edit this file manually, an example of the different possible properties is in the `config/env.example.json` file.

You can also find all of the properties in the [documentation](https://doc.aquila-cms.com/#/Get_started/Configuration)

### Go back to the installation page

If you want to go back to the installation page, you can remove the `env.json` file in the **`config/`** folder.
