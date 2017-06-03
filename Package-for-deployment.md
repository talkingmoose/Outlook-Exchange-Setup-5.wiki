The final step is to package the scripts, configuration profile and launch agent for deployment.

The **Package for Deployment** app bundled with **Outlook Exchange Setup 5** creates an Apple Installer package with the contents of the ROOT and Scripts folders. Use your favorite deployment tool to push your package to your target machines:
* Apple Remote Desktop
* Casper
* munki
* Any deployment system that supports Apple Installer packages

Note: The **Package for Deployment** app may display a message that it cannot find the ROOT and Scripts folders.

![Package folder hierarchy](https://raw.githubusercontent.com/wiki/talkingmoose/Outlook-Exchange-Setup-5/images/rootfoldernotfoundpng.png)

Work around this issue by moving the **Package for Deployment** app out of the Package folder to a new location such as Desktop. Run the app again and navigate back to the Package folder. Choose this location while displaying the ROOT and Scripts folders.