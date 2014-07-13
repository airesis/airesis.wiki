##1 - Scaricare Airesis da Git
La seguente procedura di installazione è valida per qualsiasi versione di Airesis attualmente presente.
Scaricare la versione desiderata dal repository pubblico ufficiale o dal repository sul quale risiede la propria fork personalizzata.
`git clone git://github.com/coorasse/Airesis.git`

##2 - Configurare l’applicazione
configurare l’applicazione modificando i seguenti file:

`database.yml`
copiare il file database.yml.example in  database.yml impostando sotto la sezione development la connessione al database. Inserire il nome di un database ancora inesistente che verrà creato in automatico.

Attenzione: la password della sezione development deve coincidere con la password di postgresql che avete installato in precedenza, altrimenti non riuscirà a collegarsi per creare le tables.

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


###2.1 - Application and Database Initialization
Install Bundler with

`gem install bundler`

Install necessary gems with
`bundle install`

Creare il database e popolarlo con le informazioni iniziali tramite il comando
`rake db:setup`

Inizializzare l’applicazione con
`rails s -e development`

L’applicazione sarà ora started and running e raggiungibile su http://localhost:3000. 

# 3. Installazione dei servizi
I servizi da eseguire sono i seguenti:
* Un’istanza di resque:scheduler (schedulatore di eventi)
* Almeno una istanza di resque:work (processore servizi Rails)
* Server Faye  (RealTime publisher)
* SOLR (indicizzatore contenuti)
* Redis (database noSQL per cache e code)
* Postgres  (database)

