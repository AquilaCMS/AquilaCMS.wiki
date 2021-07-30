# <h1 style="font-size:50px">Architecture</h1>

Aquila CMS uses MondoDB and [Node.js](https://nodejs.org/en/)

Aquila is divided in three major parts :
the front end, the backOffice, and the API.

- The front end is what the user sees
- The backoffice is where you can change how the website functions and what users will see on the front end
- The API is used by both the front and the backoffice

The Front end is in the directory `AquilaCMS/themes/`. In this directory, you can place any theme that you want to use

The backOffice is in the directory `AquilaCMS/backoffice/`

Lastly, the API is composed of two parts :

- the directory `AquilaCMS/routes/`
- the directory `AquilaCMS/services/`

Here is a diagram that represents Aquila :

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
