_This guide explains how to install Airesis locally. In the development mode you can make changes (graphic or otherwise ...) to your folk before use it in production mode, or support the team in software development._ 

_This guide is based on **Airesis v. 4.0.16** and will refer to **Ubuntu Desktop 14.04 64-bit** (a Debian Based distribution) and then some commands may be different or not be present in other distributions non-Debian._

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

## 2. Install Airesis in Development mode
### 2.1 Download coorasse/Airesis from Git

* Install Git with the command 

> sudo apt-get install git

* Download the desired version from the repository public official or from the repository of your fork customized.

> git clone git://github.com/coorasse/Airesis.git

### 2.2 Configure the application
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

### 2.3 Installation and first start of Airesis in Development mode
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

Warning: SOLR requires Java to start , if it is not installed, you can do it with the command `sudo apt-get install openjdk-7-jdk`

* Start Sidekiq with the command 

> sidekiq

-------------------------------------------------------------------------------------
## 3. Tips
### 3.1 Problem of Indexing content
If while using Airesis, you notice that your proposals, blogs, groups, are not properly indexed in their respective categories, proceed as follows

1.) Temporarily disable Sidekiq with `Ctrl+C`

2.) In a new terminal from the Airesis issue folder use the command `rake sunspot:solr:reindex`

3.) Reactivated Sidekiq

### 3.2 Problem opening the database in PgAdmin
If you can not access the Airesis database from PgAdmin, just restart PostgreSQL with the command `sudo service postgresql restart` 

### 3.3 Startup problem Sidekiq in Redis
If you can not boot Sidekiq because the Redis server is already started, simply restart it with the command `sudo service redis-server restart`
