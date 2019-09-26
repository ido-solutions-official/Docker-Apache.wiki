# Appendix : Apache systemctl command

Now that you have your web server up and running, let's go over some basic management commands.

To stop your web server, type:

`sudo systemctl stop apache2`

To start the web server when it is stopped, type:

`sudo systemctl start apache2`

To stop and then start the service again, type:

`sudo systemctl restart apache2`

If you are simply making configuration changes, Apache can often reload without dropping connections. To do this, use this command:

`sudo systemctl reload apache2`

By default, Apache is configured to start automatically when the server boots. If this is not what you want, disable this behavior by typing:

`sudo systemctl disable apache2`

To re-enable the service to start up at boot, type:

`sudo systemctl enable apache2`

Apache should now start automatically when the server boots again.

***

on path `/etc/apache2/sites-available`

Let's enable the file with the a2ensite tool:

`sudo a2ensite example.com.conf`

Disable the default site defined in 000-default.conf:

`sudo a2dissite 000-default.conf`

Next, let's test for configuration errors:

`sudo apache2ctl configtest`

You should see the following output:

Output

`Syntax OK`

Restart Apache to implement your changes:

`sudo systemctl restart apache2`

***

Server Configuration
`/etc/apache2`: The Apache configuration directory. All of the Apache configuration files reside here.
`/etc/apache2/apache2.conf`: The main Apache configuration file. This can be modified to make changes to the Apache global configuration. This file is responsible for loading many of the other files in the configuration directory.
`/etc/apache2/ports.conf`: This file specifies the ports that Apache will listen on. By default, Apache listens on port 80 and additionally listens on port 443 when a module providing SSL capabilities is enabled.
`/etc/apache2/sites-available/`: The directory where per-site virtual hosts can be stored. Apache will not use the configuration files found in this directory unless they are linked to the sites-enabled directory. Typically, all server block configuration is done in this directory, and then enabled by linking to the other directory with the a2ensite command.
`/etc/apache2/sites-enabled/`: The directory where enabled per-site virtual hosts are stored. Typically, these are created by linking to configuration files found in the sites-available directory with the a2ensite. Apache reads the configuration files and links found in this directory when it starts or reloads to compile a complete configuration.
`/etc/apache2/conf-available/`, `/etc/apache2/conf-enabled/`: These directories have the same relationship as the sites-available and sites-enabled directories, but are used to store configuration fragments that do not belong in a virtual host. Files in the conf-available directory can be enabled with the a2enconf command and disabled with the a2disconf command.
`/etc/apache2/mods-available/`, `/etc/apache2/mods-enabled/`: These directories contain the available and enabled modules, respectively. Files in ending in .load contain fragments to load specific modules, while files ending in .conf contain the configuration for those modules. Modules can be enabled and disabled using the a2enmod and a2dismod command.

***

Server Logs
`/var/log/apache2/access.log`: By default, every request to your web server is recorded in this log file unless Apache is configured to do otherwise.
`/var/log/apache2/error.log`: By default, all errors are recorded in this file. The LogLevel directive in the Apache configuration specifies how much detail the error logs will contain.


*** 
Try checking logs on
`/usr/local/apache2/logs`