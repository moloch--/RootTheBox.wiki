# Table of Contents  
* [Installing Git](#Installing-Git) 
  * [Updating RTB](#Updating-RTB)
* [Install Dependencies](#Install-Dependencies)
* [Database Setup](#Database-Setup)
* [Autostart at boot _(optional)_](#Autostart-optional)
* [Application Configuration](#Application-Configuration)
* [Game Setup](#Game-Setup)
* [Avatar Packs _(optional)_](#Avatar-Packs-optional)
* [SSL/TLS/HTTPS _(optional)_](#SSLTLSHTTPS-optional)
* [Pypy _(optional)_](#Pypy-optional)
* [Nginx _(optional)_](#Nginx-optional)
* [Debugging](#Debugging)

## Installing Git
1. ```sudo apt-get install git```
1. Clone the Github repo, ```git clone git://github.com/moloch--/RootTheBox.git```
1. Switch into the repo directory, ```cd RootTheBox```

#### Updating RTB
* Pull the Github repo, ```cd RootTheBox``` then `git pull`
* Alternatively: `rootthebox.py --update` (calls `git pull`)

## Install Dependencies
#### Docker installation
1. Follow [Docker Deployment](https://github.com/moloch--/RootTheBox/wiki/Docker-Deployment) instructions

#### Direct installation
1. Run the dependency installation script, ```sudo ./setup/depends.sh``` follow on screen prompts

If you are on any operating system other than Ubuntu/Debian, you will need to install the [dependencies](https://github.com/moloch--/RootTheBox/wiki/Dependencies) manually, or at least until I get around to improving the setup script.  On Windows, memcached needs to be manually downloaded and run prior to launching the framework.

## Database Setup
Root the Box supports MySQL, SQLite, and Postgres.

### MySQL
1. Login to mysql ```sudo mysql -u root -p```
1. Create a local user ```create user '<user>'@'localhost' identified by '<password>';```   Remember your \<user\> and \<password\>, we'll need these later.
1. Create the database ```create database rootthebox character set utf8mb4;```
1. Setup database permissions ```grant all on rootthebox.* to '<user>'@'localhost';```
1. Exit MySQL ```exit```
1. Clear your MySQL history ```echo "" > ~/.mysql_history```

### Postgres
1. You will need to install the Python Postgres driver, this _is not_ automatically installed by the setup scripts, you can easily install it using ```sudo pip install py-postgresql```
1. Updated your configuration file accordingly

### SQLite
1. No setup required, just edit your .cfg file; find the __[Database]__ section and set __sql_dialect__ to __sqlite__ a database file will be created based on the __sql_database__ setting.

## Autostart _(optional)_

On servers using SystemD, you can setup a service to start RTB at boot time. For this you can find an example service in `setup/rtb.service` that you can copy to `/etc/systemd/system`. To install and enable it, do the following :

```
cp setup/rtb.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable rtb
```

Then, to start it, `systemctl start rtb` and check its status with `systemctl status rtb`. To examine the logs, `journalctl -u rtb -f`.

## Application Configuration
* First create a default configuration file by executing the following command:

```./rootthebox.py --save``` 

This should create a file in ```./files/rootthebox.cfg``` with the default config; (_note: `./files/` is the only directory where the application user needs write-access_). These directories can also be optionally changed via the command line interface or thru the config file.

* Find the __[Database]__ section, and edit settings accordingly.
* Be sure to whitelist any IP addresses that need access to the admin interface. This can be done by editing the __admin_ips__ setting, in the __[Server]__ section.
* Ensure that __origin__ is set correctly under the __[Server]__ section, this will be used for websocket connections; if any real-time features are not working properly (notifications, scoreboards, etc) this setting is most likely incorrect.
* To access the admin interface memcached need to be started: `sudo systemctl start memcached`

Edit any other applicable settings, please note that you can also modify some settings from the administrative web interface later. For an explanation of each settings please see the [configuration details](https://github.com/moloch--/RootTheBox/wiki/Configuration-File-Details) page.

## Game Setup
* Next we need to create and initialize the database tables, execute the following command (you only need to do this once): 

```./rootthebox.py --setup=prod```

* Optionally, run ```./rootthebox.py --xml foo.xml``` to import any XML file(s), you can also import/export XML files later through the web interface.
* You may also optionally recompile the Windows botnet binaries if you don't trust the ones from the repo, this can be done using the __bot/build_bot.py__ script (requires Py2Exe). *(I'm planning to add cross-compile support at a later time)*
* Run the application ```./rootthebox.py --start```  or if you want to use pypy ```pypy rootthebox.py --start``` 
* Open a Web browser and go to _http://\<domain\>:\<port\>_ and you should be greeted with a splash screen.

If everything seems to be working move on to the [game setup](https://github.com/moloch--/RootTheBox/wiki/Game-Setup-Tutorial). __NOTE:__ The admin web interface can only be accessed from whitelisted ip addresses, by default only `localhost` is whitelisted.  If you need to reset the admin password, you can do so via the recovery console `./rootthebox.py --recovery`

## Avatar Packs _(optional)_

Some preformatted Avatar images have been assembled to make getting started a little easier: [Marvel User Pack](https://drive.google.com/open?id=100my3UEBXAFDHAAsl-5By5TPk6JrZ1LO) and [Assorted Team Pack](https://drive.google.com/open?id=1aeAeAuNulJVd2w5ADhBlmP1WqdpzDpjz) ```(pw: rootthebox)```.  Extract the packs into the relevant user or team directories under ```files/avatars```.  Have an Avatar Pack we should distribute?  Let us know.

## SSL/TLS/HTTPS _(optional)_
1) Get cert - self-signed or issued

    - CA-signed example: [Let's Encrypt](https://letsencrypt.org/) works great
    - Self-signed example: `sudo openssl req -x509 -nodes -days 365 -newkey rsa:4096 -keyout domain.key -out domain.crt`

2) Edit your RTB configuration file [Server section](https://github.com/moloch--/RootTheBox/wiki/Configuration-File-Details#ssl).

    - ssl = True
    - certfile = "path/to/domain.crt"
    - keyfile = "path/to/domain.key"

## Pypy _(optional)_

Root the Box runs well on the [Pypy](http://pypy.org/) v2.4 (Python 2.7.x) JIT Python implementation. You can find [instructions here](http://pypy.readthedocs.org/en/latest/build.html) for building the latest version of Pypy on your platform. There are also binary releases available [here](http://pypy.org/download.html). Please note the you will need to install the [dependencies](https://github.com/moloch--/RootTheBox/wiki/Dependencies) into Pypy's site-packages; this is easy to do if you install Pip into Pypy's directory, for example:

```
$ curl -O https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py
$ ./pypy-2.4/bin/pypy get-pip.py
$ ./pypy-2.4/bin/pip install tornado
```

## Nginx _(optional)_

You may wish to use [Nginx](http://nginx.com/) in front of Root the Box; this can be useful for a variety of things. For example we can offload serving static content to Nginx, there is a sample Nginx config file distributed with Root the Box in the `setup/` directory. However, you may need to make modifications depending on your platform. If you do use Nginx it is important to firewall off Root The Box's listen port so that it can only talk to Nginx, and enable `x_headers` in your Root the Box configuration.  If a Content-Security-Policy is applied, style-src should be set to allow unsafe-inline.  See [Deployment With Nginx](https://github.com/moloch--/RootTheBox/wiki/Deployment-With-Nginx)

## Debugging

If you run into problems and need to debug here are some useful commands to help, **be warned running the application in debug mode will disable certain security features**

* Start the application in debug mode: ```rootthebox.py --start --debug```
* Increase the verbosity of  the logs: ```rootthebox.py --start --logging=debug```
* All of the above: ```rootthebox.py --start --debug --logging=debug```
* All of the above and log SQL queries: 

```rootthebox.py --start --debug --logging=debug --log_sql```

* Write the logs to a file:

```rootthebox.py --start --logging=debug --log_file_prefix=./files/rtb.log```

* Recovery Console:

```rootthebox.py --recovery```