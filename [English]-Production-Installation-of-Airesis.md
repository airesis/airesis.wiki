Install Airesis has never been easier! With the production mode you are ready to go online and open to the public!

_This guide is tested on a **Ubuntu Server 14.10 64-bit** VPS **Airesis v. 4.1.0.1**, and will refer to **Airesis v. 4.1.0.1**._

## 1. Configure your VPS
### 1.1 Create a new user
* Create a new user with the command

> adduser _username_

* Grant sudo permissions to the user created

> sudo adduser _username_ sudo

* Disconnect root

> logout

 Access with the newly created user

### 1.2 Install minimal GUI
Some VPS does not have a graphical interface installed. This step allows you to be able to easily install a GUI. You can manage the PostgreSQL database from PgAdmin, or easily manage files Airesis.

* Upgrade Ubuntu Server

> sudo apt-get update && sudo apt-get upgrade

* Install server x2go

> sudo apt-get install software-properties-common

> sudo apt-add-repository ppa:x2go/stable

Press `Enter` to add the repository.

> sudo apt-get update 

> sudo apt-get install x2goserver x2goserver-xsession

* Install minimal GUI

> sudo apt-get install xfce4

* Restart the server

> sudo reboot

At this point, the server VPS is accessible from the graphical interface.

* Configure x2go client on your computer

Once downloaded, open the x2go client on the computer from you want to access the server, create a new session and configure in this way:

`host: address server`

`login: username`

`SSH port: 22`

`session type: XFCE`

Now start and enter the password of your user to access the GUI.

### 2 Installation
* First of all you need to install and run Airesis in development mode. To do so follow [this](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Installation-of-Airesis-(development-mode)) guide.

* Download the installation script of production mode from [this](https://drive.google.com/file/d/0B9GQUJ2Qzr5IdFdZQWk5cFBmWkE/view?usp=sharing) address.

* Grant execute permissions with command `chmod +x setup-prd_airesis4EN.sh`

* Start the script with command `sudo ./setup-prd_airesis4EN.sh`

* Be patient, the installation will last about 15 minutes and will install all the necessary requirements.

* Once the installation is finished, you will need to configure your ssl certificates, because Airesis using https.

* Create your public key and your Web Server SSL certificate for your domain. You can get one free through [StartSSL](https://www.startssl.com/)

* Enter all the necessary files in `Airesis/ssl` folder.

* Open terminal and start Airesis on port 443 with the command `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Warning:** replace _/Airesis/ssl/_ with the correct location of your key and your certificate.
**Warning:** the standard port for `https` is `443`.

* At this point you have to set the URL redirect of your site from `http` to `https`, this can be done through the DNS of your domain. Or you can use the service [Cloudflare](https://www.cloudflare.com/) to use the URL Forwarding.

* Finally start the sub-processes of Airesis using the same mode commands used in development mode.





* Install the Tilda terminal
The base terminal of XFCE does not allow you to perform some functions (such as copy and paste).

> sudo apt-get install tilda

* Install Thunar
Thunar is a file manager that will allow you to compress and extract archives on XFCE easily.

> sudo apt-get install thunar-archive-plugin

## 2. Configure Airesis requirements
### 2.1 Updating the environment with the command

> sudo apt-get update && sudo apt-get upgrade

### 2.2 Install RVM
* RVM, can be installed / called with the following commands

> sudo apt-get install curl 

> gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

> \curl -sSL https://get.rvm.io | bash -s stable 

> source ~/.rvm/scripts/rvm

### 2.3 Install Ruby
* install Ruby 2.1.0

> rvm install 2.1.0

* define Ruby 2.1.0 version system default

> rvm use 2.1.0 --default

* at the end give the command

> ruby -v

to verify the correct installation.

### 2.4 Install PostgreSQL 9.4 & pgAdmin
Download the package needed from [this](http://www.enterprisedb.com/products-services-training/pgdownload) address. The installation will include automatically also pgAdmin.

To install it, open terminal in the location of the file, grant permissions with the command `chmod +x file-name.run` and then open it with the command `sudo ./file-name.run`.

### 2.5 Recommended: pgAdmin
With pgAdmin you can easily manage the PostgreSQL database of Airesis through the graphical interface .

* To connect to the database:

 Name: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _ the password you entered in PostgreSQL_

### 2.6 Install Redis IO
* You must also install Redis IO. The command is the following:

> sudo apt-get install redis-server

## 3. Production Installation of Airesis
### 3.1 Download coorasse/Airesis from Git

* Install Git with the command 

> sudo apt-get install git

* Download the desired version from the repository public official or from the repository of your fork customized.

> git clone git://github.com/coorasse/Airesis.git

### 3.2 Configure the application
* rename the file `database.example.yml` in `database.yml`

In this file you can change the username and password of the database Airesis.

**Warning:** database passwords of Airesis must match the password of PostgreSQL installed previously.

* rename the file `application.example.yml` in `application.yml`

In this file are inserted constants needed to run Airesis.
You can also refer to this detailed guide: [How to configure "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-%22application.xml%22)

* rename the file `paypal.example.yml` in `paypal.yml`

In this file you can add the data for donations through PayPal.

* configure `config/initializer/constants.rb`

You can change some principal constants.

### 3.3 Start Airesis in Production mode
* Set the terminal in the location of the folder of your Airesis (Example. `cd Airesis`)

* Install the Bundler with the command

> gem install bundler

* Install the packages _libpq-dev_ and _libqt4-dev_ _imagemagick_ with the command

> sudo apt-get install libpq-dev libqt4-dev imagemagick

* Install the gems you need with the command

> DEBUG=1 bundle install 

the operation will take a bit 'of time. Be patient.

* Install the _airesis_production_ database

> rake db:setup RAILS_ENV=production

* Create folder _Airesis/private/elfinder_ with the command

> mkdir -p private/elfinder

* Compile the assets necessary for the production mode

> rvmsudo rake assets:precompile RAILS_ENV=production

the operation will take a bit'of time. Be patient.

Warning: To recompile them a second time, you must first delete the old ones using the command `rvmsudo rake assets:clobber`.

* Open the file Airesis/config/environments/production.rb and change so

`config.serve_static_assets = true`

* Start Airesis in production mode on port 80

> rvmsudo rails s -p 80 -e production

The application will now be launched and accessed at [http://localhost](http://localhost)

To close Airesis just press simultaneously in the terminal `Ctrl+C`.

* The commands to start SORL in production mode are

To start:

> rvmsudo rake sunspot:solr:start RAILS_ENV=production

To turn it off:

> rvmsudo rake sunspot:solr:stop RAILS_ENV=production

Warning: SOLR requires Java to start , if it is not installed, you can do it with the command `sudo apt-get install openjdk-8-jdk`

* Start Sidekiq in production mode with the command 

> rvmsudo sidekiq -e production

-------------------------------------------------------------------------------------
## 4. [Start Airesis in HTTPS with SSL](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-start-Airesis-in-HTTPS-with-SSL)
-------------------------------------------------------------------------------------
## 5. Tips
### 5.1 Problem of Indexing content
If while using Airesis, you notice that your proposals, blogs, groups, are not properly indexed in their respective categories, proceed as follows

1.) Temporarily disable Sidekiq with `Ctrl+C`

2.) In a new terminal from the Airesis issue folder use the command `rvmsudo rake sunspot:solr:reindex RAILS_ENV=production`

3.) Reactivated Sidekiq

### 5.2 Problem opening the database in PgAdmin
If you can not access the Airesis database from PgAdmin, just restart PostgreSQL with the command `sudo service postgresql restart` 

### 5.3 Startup problem Sidekiq in Redis
If you can not boot Sidekiq because the Redis server is already started, simply restart it with the command `sudo service redis-server restart`