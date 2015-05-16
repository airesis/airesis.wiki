Install Airesis has never been easier! With the production mode you are ready to go online and open to the public!

_This guide is tested on a **Ubuntu Server 14.10 64-bit** VPS **Airesis v. 4.1.0.1**, and will refer to **Airesis v. 4.2.0**._

## 1. Configure your VPS
###1.1 Create a new user
* Create a new user with the command

> adduser username

* Grant sudo permissions to the user created

> sudo adduser username sudo

* Disconnect root

> logout

* Access with the newly created user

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

### 2. Installation
* First of all you need to install and run Airesis in development mode. To do so follow [this](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Installation-of-Airesis-(development-mode)) guide.

* Download the production installation script from [this](https://drive.google.com/file/d/0B9GQUJ2Qzr5IWkRUY1FJYzBfaVU/view?usp=sharing) address.

* Grant execute permissions with command

> chmod +x setup-prd_airesis4EN.sh

* Start the script with command

> sudo ./setup-prd_airesis4EN.sh

* Be patient, the installation will last about 15 minutes and will install all the necessary requirements.

* Once the installation is finished, you will need to configure your ssl certificates, because Airesis using https.

* Create your public key and your Web Server SSL certificate for your domain. You can get one free through [StartSSL](https://www.startssl.com/)

* Enter all the necessary files in `Airesis/ssl` folder.

* Open terminal and start Airesis on port 443 with the command `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Warning:** replace `ssl.key` and `ssl.crt` with the correct names of your ssl key and your ssl certificate.

**Warning:** the standard port for `https` is `443`.

* At this point you have to set the URL redirect of your site from `http` to `https`, this can be done through the DNS of your domain. Or you can use the service [Cloudflare](https://www.cloudflare.com/) to use the URL Forwarding.

* Finally start the sub-processes of Airesis using the same mode commands used in development mode.

### 2. Recall RVM
Every time you use a new instance of terminal to start Airesis or its processes, run this command first

> source /etc/profile.d/rvm.sh

### 4. Processes commands
* SOLR Commands (indexer content):

To start it:

> rvmsudo rake sunspot:solr:start RAILS_ENV=production

To stop it: 

> rvmsudo rake sunspot:solr:stop RAILS_ENV=production

* Sidekiq Commands

To start it:

> rvmsudo sidekiq -e production

-------------------------------------------------------------------------------------
## 5. Tips
### 5.1 Obtain permission of Airesis folder
In order to get write permissions to edit Airesis folders and files, use the following command

> sudo chmod -R 777 Airesis

### 5.2 Cancel public assets
To clear the public assets, use the following command

> rvm rake assets:clobber

### 5.3 Problem of Indexing content
If while using Airesis, you notice that your proposals, blogs, groups, are not properly indexed in their respective categories, proceed as follows

1.) Temporarily disable Sidekiq with `Ctrl+C`

2.) In a new terminal from the Airesis issue folder use the command `rvmsudo rake sunspot:solr:reindex RAILS_ENV=production`

3.) Reactivated Sidekiq

### 5.4 Problem opening the database in PgAdmin
If you can not access the Airesis database from PgAdmin, just restart PostgreSQL with the command `sudo service postgresql restart` 

### 5.5 Startup problem Sidekiq in Redis
If you can not boot Sidekiq because the Redis server is already started, simply restart it with the command `sudo service redis-server restart`