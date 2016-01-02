### WAMP Interface

The WAMP interface features auto-saving checkbox selections so the next time the application is opened, the settings will match the previous run. The Edit menu is used to edit the startup configurations for the web server and database applications. The View menu is used to view the running configurations. Any changes made through the View menu will be overridden when the Turn On button is clicked. In order for the components to run smoothly, the WAMP application uses values from the Settings menu to update placeholders in startup configurations. SurfStack WAMP is completely portable so if you click the Turn Off button and then move the complete WAMP folder structure to a different hard drive or folder, it will function exactly the same. The WAMP was designed to be completely portable and configurable to meet the needs of development teams.

![Interface](https://cloud.githubusercontent.com/assets/2394539/12073628/d656c412-b0f5-11e5-8bba-7b685d86b636.png)

***

### Menu System

The Tools menu contains items which point to .script files. These .script files are actually batch files with replaceable values for folder paths. The scripts are designed to easily install popular PHP tools and provide command line interfaces to further customization.

![Script Automation](https://cloud.githubusercontent.com/assets/2394539/12073629/d657ff58-b0f5-11e5-9e22-ba80b57db338.png)

***

### PHP Tool Scripts

When an item in the Tools menu is clicked, the WAMP will convert the .script file to a .cmd file and then execute it in a visible command prompt window. When the script finishes running, it will prompt to press Enter and then the window will close.

![PHP Tool Scripts](https://cloud.githubusercontent.com/assets/2394539/12073630/d65bbdc8-b0f5-11e5-9e42-6513b6a93957.png)