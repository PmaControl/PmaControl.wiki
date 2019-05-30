# Plugin construction :

If you want to add a plugin to PMAControl u have to submit a plugin to 68koncept.
A plugin is a zip archive named "v1.2.zip" where 1.2 is the version of the plugin.

The plugin will be put in the name of the plugin directory.

The first level of the archive must be composed of a directory named "PluginName-VersionNumber" in this form : "Name-1.2"
In this directory u have this structure :
Name-1.2
|-controller // your new controller files for your plugin
|-sql
| |-install.sql
| |-uninstall.sql
| |-update.sql
|-view // you new view files for your plugin
image.jpg or image.png
install.php
uninstall.php
upgrade.php
 