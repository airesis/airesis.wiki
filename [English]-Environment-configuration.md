Install any version of Linux on your machine.

_This guide is based on **Airesis v. 4.0.13.1** and will refer to **Ubuntu 14.04 64-bit** (a Debian Based) and then some commands may be different or not be present in other distributions non-Debian._

Updating the environment with the command

> sudo apt-get update && sudo apt-get upgrade

## 1. Install Ruby
* To install Ruby must use rvm and must be typed the following command

> sudo apt-get install curl && \curl -L https://get.rvm.io | bash && source ~/.rvm/scripts/rvm

* install Ruby 2.1.0

> rvm install 2.1.0

* define Ruby 2.1.0 version system default

> rvm use 2.1.0 --default

* at the end give the command
> ruby -v
to verify the correct installation.

## 2. Install Rails
* install rails

> gem install rails

the operation will take a bit 'of time. Be patient.

## 3. Install PostgreSQL 9.3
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

## 4. Install Redis IO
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

Once completed this guide you can switch to the guide [Airesis Installation](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Airesis-Installation)