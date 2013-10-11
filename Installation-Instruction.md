Here is a complete list of operations to install Airesis on your machine.
We suggest you to use a Debian-based Distribution but the steps are the same on a Windows Environment too.
When there will be difference between Debian and Windows they will be underlined.
It's taken from an Italian Guide so it will be in Italian Language and we will slowly translate it.
Maybe you can help us doing it! ;)

# 1. Preface
Questa guida permette, se seguita passo passo, di installare completamente Airesis su un sistema Linux con distribuzione Debian senza difficoltà. 
Airesis necessita di diversi servizi e configurazioni per essere avviato. 
Si tratta di una applicazione RubyOnRails standard quindi qualsiasi procedura di installazione di una applicazione di questo tipo va bene. 
In questa guida copriremo sia l'installazione di tutte le applicazioni necessarie che la configurazione iniziale necessarie per lo **sviluppo**. 
Per l'installazione di Airesis in produzione su un proprio server ci si può rivolgere al Team di Sviluppo che fornisce servizi di assistenza e manutenzione.

# 2. Preparazione dell'ambiente
Installare una qualsiasi versione di Linux sul server. La guida farà riferimento ad una distribuzione Debian Based e quindi alcuni comandi potrebbero non essere presenti in distribuzioni non derivate da debian.

Aggiornare l’ambiente tramite il comando

sudo apt-get update && sudo apt-get upgrade

## 2.1. Installare Ruby
Per installare Ruby si utilizza rvm e devo essere digitati i seguenti comandi
`sudo apt-get install curl`
`\curl -L https://get.rvm.io | bash -s stable`
`source ~/.rvm/scripts/rvm`

rvm indicherà le dipendenze necessarie con il comando
`rvm requirements`

installare le dipendenze indicate tramite un comando simile al seguente:
`sudo apt-get --no-install-recommends install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev libgdbm-dev ncurses-dev automake libtool bison subversion pkg-config libffi-dev`

installare Ruby 1.9.3
`rvm install 1.9.3`

definire Ruby 1.9.3 la versione di default del sistema
`rvm use 1.9.3 --default`

al termine dare il comando
`ruby -v`

per verificare la corretta installazione.

## 2.2. Installare Rubygems
`rvm rubygems current`

## 2.3. Installare Rails
`gem install rails`
l'operazione impiegherà un po’ di tempo. Pazientare.

## 2.4. Installare PostgreSQL 9.1
`sudo apt-get install postgresql-9.1`

modificare la password dell’utente postgres con
`sudo -u postgres psql template1`
`ALTER USER postgres with encrypted password 'your_password';`
`\q`

aprire il file
`sudo nano /etc/postgresql/9.1/main/pg_hba.conf`

e modificare la riga
`local all postgres`
con
`local all postgres md5`

riavviare postgres
`sudo service postgresql restart`

## 2.5. Installare Redis IO
E' indispensabile installare anche Redis IO. La procedura è la seguente:
`sudo apt-get install redis-server`

# 3. Installare Airesis

##3.1 - Scaricare Airesis da Git
La seguente procedura di installazione è valida per qualsiasi versione di Airesis attualmente presente.
Scaricare la versione desiderata dal repository pubblico ufficiale o dal repository sul quale risiede la propria fork personalizzata.
`git clone git://github.com/coorasse/Airesis.git`

##3.2 - Configurare l’applicazione
configurare l’applicazione modificando i seguenti file:

`database.yml`
impostando sotto la sezione development la connessione al database. Inserire il nome di un database ancora inesistente che verrà creato in automatico.

`environment.rb`
Compilare le costanti necessarie per i vari servizi di IdentityProvider (se utilizzati), GoogleMaps e Recaptcha.

`production.rb`
impostare la url del sito

`config/initializer/resque.rb`
connection to Redis.IO

`config/initializer/constants.rb`
website name and contact email addresses

`config/initializers/maktoub.rb`
layout e email settings


3.2 - Application and Database Initialization
Install Bundler with

`gem install bundler`

Install necessary gems with
`bundle install`

Creare il database e popolarlo con le informazioni iniziali tramite il comando
`rake db:setup`

Inizializzare l’applicazione con
`rails s -e development`

L’applicazione sarà ora started and running e raggiungibile su http://localhost:3000. 

# 4. Installazione dei servizi
I servizi da eseguire sono i seguenti:
* Un’istanza di resque:scheduler (schedulatore di eventi)
* Almeno una istanza di resque:work (processore servizi Rails)
* Server Faye  (RealTime publisher)
* SOLR (indicizzatore contenuti)
* Redis (database noSQL per cache e code)
* Postgres  (database)

