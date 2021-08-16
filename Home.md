Welcome to the pxp-cli wiki!

# PXP-CLI
- The PXP-CLI is a generator for pxp-ui and pxp-nd.
## Install
- In the console we execute this command, once the command is executed the generator will be installed.

	`npm install -g cli-pxp`

- If you have linux or mac, the command to install cli-pxp is as follows.

	`sudo npm install -g cli-pxp`

- In windows if you have any problems with the pxp command, it could be related to a path issue,
you can check your configuration on your computer.

## Using PXP-CLI
- To get more information about the generator, run this command.

	`pxp --help`

- This is what will appear on the console.

```
  _ ____  ___ __         __ _  ___ _ __   ___ _ __ __ _| |_ ___  _ __ 
 | '_ \ \/ / '_ \ _____ / _` |/ _ \ '_ \ / _ \ '__/ _` | __/ _ \| '__|
 | |_) >  <| |_) |_____| (_| |  __/ | | |  __/ | | (_| | || (_) | |   
 | .__/_/\_\ .__/       \__, |\___|_| |_|\___|_|  \__,_|\__\___/|_|   
 |_|       |_|          |___/
=======================================================================

  Generator for pxp-ui and pxp-nd

  Usage
    $ pxp

  Options
    --newBackend,  -b  Generate new backend project pxp-nd
     --newUi,       -u  Generate new UI project pxp-ui
    --entity,     -e  Generate model pxp-nd from database
    --newEntity, -ne  Generate new entity file
    --controller, -c  Generate controller pxp-nd
    --relation,   -r  Generate model relations pxp-nd
     --grid,       -g  Generate Grid for pxp-ui
     --form,       -f  Generate Form for pxp-ui
     --version,     -v  Current version for pxp-cli

  Examples
    $ pxp --entity
```
- to have the latest version run this command.

	`npm install -g cli-pxp@latest`

- if you have linux or mac use the following command.

	`sudo npm install -g cli-pxp@latest`

- You can use the generator to create new backend, new ui, entity, new entity, controller, relation, grid, form and see the version.
- To install a new instance of PXP-ND please follow this link.
 
 https://github.com/kplian/pxp-nd/wiki/Installation-@pxp-nd

- To install a new instance of PXP-UI please follow this link.

 https://github.com/kplian/pxp-ui/wiki/Install-pxp-ui-with-pxp-cli
