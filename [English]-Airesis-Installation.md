This guide explains how to configure and install Airesis on its own server .

_This guide is based on **Airesis v. 4.0.15** and will refer to an **VPS** based on **Ubuntu Server 14.04 64-bit** (a Debian Based distribution) and then some commands may be different or not be present in other distributions non-Debian._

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

### 1.3 [Optional] Additional Tools
* Install the Tilda terminal
The base terminal of XFCE does not allow you to perform some functions (such as copy and paste).

> sudo apt-get install tilda

* Install Thunar
Thunar is a file manager that will allow you to compress and extract archives on XFCE easily.

> sudo apt-get install thunar-archive-plugin


## 1. Configure Airesis requirements
### 1.1 Updating the environment with the command

> sudo apt-get update && sudo apt-get upgrade

### 1.2 Install RVM
* RVM, can be installed / called with the following commands

> sudo apt-get install curl 

> gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

> \curl -sSL https://get.rvm.io | bash -s stable 

> source ~/.rvm/scripts/rvm

### 1.3 Install Ruby
* install Ruby 2.1.0

> rvm install 2.1.0

* define Ruby 2.1.0 version system default

> rvm use 2.1.0 --default

* at the end give the command

> ruby -v

to verify the correct installation.

### 1.4 Install PostgreSQL 9.3
* install it with the command

> sudo apt-get install postgresql postgresql-contrib

* enter in template1 with command

> sudo -u postgres psql template1

* change the password of the user postgres with the following command
 
> ALTER USER postgres with password 'your_password';

 (change **_your_password_** with the password that you want to insert)

> \q

* open the file "pg_hba.conf" with the command

> sudo nano /etc/postgresql/9.3/main/pg_hba.conf

 and change the line _**local all postgres peer**_ with _**local all postgres md5**_

 saved the change with `Ctrl+O` and then `Enter`. Finally outputs with `Ctrl+X`

* restart PostgreSQL

> sudo service postgresql restart

### 1.5 Install Redis IO
* You must also install Redis IO. The command is the following:

> sudo apt-get install redis-server

### 1.6 Recommended: pgAdmin
It is recommended to use pgAdmin for managing PostgreSQL databases of Airesis.

* To install pgAdmin

> sudo apt-get install pgadmin3

* To connect to the database:

 Name: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _ the password you entered in PostgreSQL_















## 1. Install Ruby
* To install Ruby must use rvm and must be typed the following command

> sudo apt-get install curl && \curl -sSL https://get.rvm.io | bash -s stable && source ~/.rvm/scripts/rvm

* install Ruby 2.1.0

> rvm install 2.1.0

* define Ruby 2.1.0 version system default

> rvm use 2.1.0 --default

* at the end give the command
> ruby -v
to verify the correct installation.

## 2. Install PostgreSQL 9.3
* install postgreSQL with command

> sudo apt-get install postgresql postgresql-contrib

* enter in template1 with command

> sudo -u postgres psql template1

* change the password of the user postgres with the following command
 
> ALTER USER postgres with password 'your_password';

 (change **_your_password_** with the password that you want to insert)

> \q

* open the file "pg_hba.conf" with the command

> sudo nano /etc/postgresql/9.3/main/pg_hba.conf

 and change the line _**local all postgres peer**_ with _**local all postgres md5**_

 saved the change with `Ctrl+O` and then `Enter`. Finally outputs with `Ctrl+X`

* restart PostgreSQL

> sudo service postgresql restart

## 3. Install Redis IO
* You must also install Redis IO. The command is the following:

> sudo apt-get install redis-server

## 5. Recommended: pgAdmin
It is recommended to use pgAdmin for managing PostgreSQL databases of Airesis.

* To install pgAdmin

> sudo apt-get install pgadmin3

* To connect to the database:

 Name: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _ the password you entered in PostgreSQL_

##1. Download coorasse/Airesis from Git
* Install Git with the command 

> sudo apt-get install git

* Download the desired version from the repository public official or from the repository of your fork customized.

> git clone git://github.com/coorasse/Airesis.git

##2. Configure the application
* rename the file `database.example.yml` in `database.yml`

In this file you can change the username and password of the database Airesis.

**Warning:** database passwords of Airesis must match the password of PostgreSQL installed previously.

* rename the file `application.example.yml` in `application.yml`

In this file are inserted constants needed to run Airesis.
You can also refer to this detailed guide: [How to configure "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-%22application.xml%22)

* rename the file `paypal.example.yml` in `paypal.yml`

In this file you can add the data for donations through PayPal.

* configure `config/initializer/constants.rb`

This file shows the website used for the confirmation email during the registration process to Airesis. Also you can change some principal constants.

##3. Installation and first start of Airesis in Development mode
* Set the terminal in the location of the folder of your Airesis (Example. `cd Airesis`)

* Install the Bundler with the command

> gem install bundler

* Install the packages _libpq-dev_ and _libqt4-dev_ _imagemagick_ with the command

> sudo apt-get install libpq-dev libqt4-dev imagemagick

* Install the gems you need with the command

> DEBUG=1 bundle install 

the operation will take a bit 'of time. Be patient.

* Launch the installation of Airesis through the command (will populate the database)

> rake db:setup

* Create folder _Airesis/private/elfinder_ with the command

> mkdir -p private/elfinder

* Initialize the application with the command

> rails s

The application will now be launched and accessed at [http://localhost:3000](http://localhost:3000)

To close Airesis just press simultaneously in the terminal `Ctrl+C`.

Open a second terminal and run the following services:

* SOLR (indexer content) with the command 

To start:

> rake sunspot:solr:start

To turn it off:

> rake sunspot:solr:stop

Warning: SOLR requires Java to start , if it is not installed, you can do it with the commands `sudo apt-add-repository ppa:webupd8team/java` `sudo apt-get update` `sudo apt-get install oracle-java8-installer`

* Start Sidekiq with the command 

> sidekiq

##4. Start Airesis in Production
After configuring Airesis in Development mode, you can switch to production, necessary for the use of Airesis on its own server.

* Install the database _airesis_production_

> rake db:setup RAILS_ENV=production

* Precompile the assets necessary for the production mode

> rake assets:precompile RAILS_ENV=production

the operation will take a bit 'of time. Be patient.

Warning: To recompile them a second time, you must first delete the old ones using the command `rake assets:clobber`.

* Open the file Airesis/config/environments/production.rb and change this line in this way

`config.serve_static_assets = true`

* Start Airesis in Production Mode

> rails s -d -e production

* The commands to start SORL in production mode are

To start:

> rake sunspot:solr:start RAILS_ENV=production

To turn it off:

> rake sunspot:solr:stop RAILS_ENV=production

* Start Sidekiq with the command

> sidekiq