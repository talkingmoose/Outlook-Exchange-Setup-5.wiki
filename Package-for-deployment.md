The final step is to package the scripts, configuration profile and launch agent for deployment.

The **Package for Deployment** app bundled with **Outlook Exchange Setup 5.2.0** creates an Apple Installer package with the contents of the ROOT and Scripts folders. Use your favorite deployment tool to push your package to your target machines:
* Apple Remote Desktop
* Casper
* munki
* Any deployment system that supports Apple Installer packages