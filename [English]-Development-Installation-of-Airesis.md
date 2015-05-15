_Install Airesis has never been easier! In the development mode you can make changes (graphic or otherwise ...) to your folk before use it in production mode, or support the team in software development._ 

_This guide is tested on **Ubuntu Desktop 14.10 64-bit** and **Ubuntu Desktop 15.04 64-bit**, and it is based on **Airesis v. 4.2.0.**._

### 1. Installation
* Download the installation script for development mode from [this](https://drive.google.com/file/d/0B9GQUJ2Qzr5ILVZfdld0eVk1djA/view?usp=sharing) address.

* Grant execute permissions with command `chmod +x setup-dev_airesis4EN.sh`

* Start the script with command `sudo ./setup-dev_airesis4EN.sh`

* Be patient, the installation will last about 30 minutes and will install all the necessary requirements.

* Once the installation is completed the application will be started and accessible at [http://localhost:3000](http://localhost:3000)

* The last step is to start SOLR and Sidekiq processes through a new instance of the terminal positioned at the location of Airesis . The following commands:






### 1.5 Recommended: pgAdmin
With pgAdmin you can easily manage the PostgreSQL database of Airesis through the graphical interface .

* To connect to the database:

 Name: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _ the password you entered in PostgreSQL_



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



To close Airesis just press simultaneously in the terminal `Ctrl+C`.

Open a second terminal and run the following services:

* SOLR (indexer content) with the command 

To start:

> rake sunspot:solr:start

To turn it off:

> rake sunspot:solr:stop

Warning: SOLR requires Java to start , if it is not installed, you can do it with the command `sudo apt-get install openjdk-8-jdk`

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