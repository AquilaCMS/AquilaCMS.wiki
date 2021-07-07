# <h1 style="font-size:50px">Architecture</h1>

Aquila CMS use MondoDB and [Node.js](https://nodejs.org/en/)

Aquila use is divided in three major part :
the front end, the backoffice, and the API.

- The front end is what the client see
- The backOffice is where you can change things
- the API is used by the front and the backoffice

The Front end is in the directory `AquilaCMS/themes/`, in this directory, you can place the theme taht you want to use

The backOffice is in the directory `AquilaCMS/backoffice/`

Finally, the API is made in two part :

- the directory `AquilaCMS/routes/`
- the directory `AquilaCMS/services/`

Here is a diagram which represent Aquila :

```text
AquilaCMS
    ├── /backoffice                    # Dashboard
    │   ├── /app                       # Dashboard Angular Files
    │   ├── /aquilaCmsBlocks           # Custom Aquila Block
    │   ├── /aquilaComponents          # 
    │   ├── /assets                    # assets for differents controller
    │   ├── /css                       # css for Admin
    │   ├── /js                        # scripts
    │   ├── /lib                       # library
    │   ├── /vendor                    # JQuery
    │   └── /views                     # HTML views
    ├── /config                        # Configurations files
    │   └── env.json                   # settings file for debugging
    ├── /documentations                # 
    ├── /installer                     # Scripts for the installation
    ├── /middleware                    # 
    ├── /modules                       # Plugin repository 
    ├── /node-modules                  # Module for Node.js
    ├── /orm                           # 
    ├── /routes                        # Routes used by the API
    ├── /scripts                       # Static public 
    ├── /services                      # Services used by the API 
    ├── /themes                        # Front End 
    ├── /uploads                       # Uploads
    ├── /utils                         # Useful scripts
    ├── package.json                   # settings files
    └── server.js                      # Script to start the server
```
