**Caution:** Make sure you have completed the guide [Environment configuration](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Environment-configuration) before proceeding with the installation of Airesis.

_This guide is based on **Airesis v. 4.0.13** and will refer to **Ubuntu 14.04 64-bit** (a Debian Based) and then some commands may be different or not be present in other distributions non-Debian._

##1. Download coorasse/Airesis from Git
* Install Git with the command 

> sudo apt-get install git

* Download the desired version from the repository public official or from the repository of your fork customized.

> git clone git://github.com/coorasse/Airesis.git

##2. Configure the application
Configure the application by changing the following files:

* rename the file `database.example.yml` in `database.yml`

Here you can edit user and password database of Airesis.

**Warning:** database passwords of Airesis must match the password of PostgreSQL installed previously.

* rename the file `application.example.yml` in `application.yml`

Here you can fill in the necessary constants for the various services IdentityProvider (if used), and GoogleMaps Recaptcha.

You can also refer to this detailed guide: [How to configure "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-%22application.xml%22)

* rename the file `paypal.example.yml` in `paypal.yml`

Here you can add data for the PayPal service.

**Optional:**
* `production.rb`
set the url of the site

* `config/initializer/resque.rb`
for the connection with Redis.IO

* `config/initializer/constants.rb`
website name and contact email addresses

##3. Installation and first start of Airesis in Development mode
* Set the terminal in the location of the folder of your Airesis (Example. `cd Airesis`)

* Install the Bundler with the command

> gem install bundler

* Install the packages _libpq-dev_ and _libqt4-dev_ _imagemagick_ necessary for gems with the command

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

* Precompile the assets necessary for the production mode

> rake assets:precompile RAILS_ENV=production

the operation will take a bit 'of time. Be patient.

Warning: To recompile them a second time, you must first delete the old ones using the command `rake assets:clobber`.

* Install the database _airesis_production_

> rake db:setup RAILS_ENV=production

* Open the file Airesis/config/environments/production.rb and change this line in this way

`config.serve_static_assets = true`

* Start Airesis in Production Mode

> rails s -e production

* Open the file Airesis/config/sunspot.yml and change the path of the section _production_ from `path: /solr/production` to `path: /solr/default`

* The commands to start SORL in production mode are

To start:

> rake sunspot:solr:start RAILS_ENV=production

To turn it off:

> rake sunspot:solr:stop RAILS_ENV=production

* Start Sidekiq with the command

> sidekiq