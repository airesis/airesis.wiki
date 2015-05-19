_Install Airesis has never been easier! In the development mode you can make changes (graphic or otherwise ...) to your folk before use it in production mode, or support the team in software development._ 

_This guide is tested on **Ubuntu Desktop 14.10 64-bit** and **Ubuntu Desktop 15.04 64-bit**, and it is based on **Airesis v. 4.2.0**._

### 1. Installation
* Download the installation script for development mode from [this](https://drive.google.com/file/d/0B9GQUJ2Qzr5ISzlTVVlmNmFDOEk/view?usp=sharing) address.

* Grant execute permissions with command

> chmod +x setup-dev_airesis4EN.sh

* Start the script with command

> sudo ./setup-dev_airesis4EN.sh

* Be patient, the installation will last about 30 minutes and will install all the necessary requirements.

* Once the installation is completed the application will be started and accessible at [http://localhost:3000](http://localhost:3000)

* The last step is to start SOLR and Sidekiq processes through a new instance of the terminal positioned at the location of Airesis . The following commands:

### 2. Recall RVM
Every time you use a new instance of terminal to start Airesis or its processes, run this two commands

> \curl -sSL https://get.rvm.io | bash -s stable 

> source $HOME/.rvm/scripts/rvm

### 3. Commands
* Airesis commands:

To start it:

> rails s

To close Airesis use `Ctrl + C` macro in terminal.

* SOLR Commands (indexer content):

To start it:

> rake sunspot:solr:start

To stop it:

> rake sunspot:solr:stop

* Sidekiq Commands

To start it:

> sidekiq

To close Sidekiq use `Ctrl + C` macro in terminal.

### 4. Configure Airesis
* In `Airesis/config/application.yml` file are inserted all the Airesis constants.
You can consult this detailed guide:  [How to configure "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-%22application.xml%22) to set it at best.

* In `Airesis/config/database.yml` file, you can change the Airesis user name and password databases.

**Warning:** database passwords of Airesis must match the PostgreSQL password.
The PostgreSQL default password is `postgres`.

To change the PostgreSQL password you can use this command:

> sudo -u postgres psql -c "ALTER USER postgres with password 'postgres';"

In `Airesis/config/paypal.yml` file, you can add data for donations through the PayPal service.

### 5 Recommended: pgAdmin
With pgAdmin you can easily manage the PostgreSQL database of Airesis through a graphical interface.
pgAdmin has already been installed previously.

After opening it, use the following information to set up the connection

* To connect to the database:

 Name: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _ the password you entered in PostgreSQL_

-------------------------------------------------------------------------------------
## 6. Tips
### 6.1 Obtain permission of Airesis folder
In order to get write permissions to edit Airesis folders and files, use the following command

> sudo chmod -R 777 Airesis

### 6.2 Problem of Indexing content
If while using Airesis, you notice that your proposals, blogs, groups, are not properly indexed in their respective categories, proceed as follows

1.) Temporarily disable Sidekiq with `Ctrl+C`

2.) In a new terminal from the Airesis issue folder use the command

> rake sunspot:solr:reindex

3.) Reactivated Sidekiq

### 6.3 Problem opening the database in PgAdmin
If you can not access the Airesis database from PgAdmin, just restart PostgreSQL with the command

> sudo service postgresql restart

### 6.4 Startup problem Sidekiq in Redis
If you can not boot Sidekiq because the Redis server is already started, simply restart it with the command

> sudo service redis-server restart