**Attenzione:** Assicuratevi di aver completato la guida [Environment configuration](https://github.com/coorasse/Airesis/wiki/Environment-configuration) prima di procedere con l'installazione di Airesis.

_La guida è basata su Airesis 4.0.5 e farà riferimento ad Ubuntu 14.10 (una distribuzione Debian Based) e quindi alcuni comandi potrebbero non essere presenti o diversi in distribuzioni non derivate da debian._

##1 - Scaricare Airesis da Git
La seguente procedura di installazione è valida per qualsiasi versione di Airesis attualmente presente.

* Installare Git con il comando `sudo apt-get install git`

Scaricare la versione desiderata dal repository pubblico ufficiale o dal repository sul quale risiede la propria fork personalizzata.

* `git clone git://github.com/coorasse/Airesis.git`

##2 - Configurare l’applicazione
Configurare l’applicazione modificando i seguenti file:

* `database.yml`
copiare il file database.yml.example in database.yml impostando sotto la sezione development la connessione al database. Inserire il nome di un database ancora inesistente che verrà creato in automatico.

**Attenzione:** la password della sezione development deve coincidere con la password di PostgreSQL installato precedentemente.

* `application.yml`
copiare il file application.example.yml in application.yml 
Compilare le costanti necessarie per i vari servizi di IdentityProvider (se utilizzati), GoogleMaps e Recaptcha.

* `paypal.yml`
copiare il file paypal.yml.example in paypal.yml

* `production.rb`
impostare la url del sito

* `config/initializer/resque.rb`
connection to Redis.IO

* `config/initializer/constants.rb`
website name and contact email addresses

* `config/initializers/maktoub.rb`
layout e email settings


###2.1 - Application and Database Initialization
* Impostate il terminale nella locazione della cartella del vostro Airesis (Esempio. _cd Airesis_)

* Installare il Bundler con il comando
`gem install bundler`

* Installare i pacchetti _libpq-dev_ e _libqt4-dev_ necessari per le gemme con il comando

 `sudo apt-get install libpq-dev libqt4-dev` 

* Installare le gemme necessarie con il comando
`DEBUG=1 bundle install` 

* Lanciare l'installazione di Airesis tramite il comando
`rake airesis:setup`

Alla prima schermata premete **_Invio_** due volte per avviare l'installazione, si popolerà il database. 

In seguito il programma vi farà due domande: la prima vi chiederà se volete abilitare la registrazione ad Airesis anche tramite i social networks (scegliete premendo **_Y_** o **_N_**) la seconda vi chiederà se volete abilitare il Recaptcha (scegliete premendo **_Y_** o **_N_**).
Fatto!

* Inizializzare l’applicazione con
`rails s -e development`

* L’applicazione sarà ora started and running e raggiungibile su [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

# 3. Installazione dei servizi
I servizi da eseguire sono i seguenti:
* SOLR (indicizzatore contenuti) con il comando `bundle exec rake sunspot:solr:start`
  
(ricordate che SOLR necessita di Java Runtime per avviarsi, se non lo tenete installato potete farlo con il comando `sudo apt-get install default-jre`)

* Un’istanza dello schedulatore di eventi con il comando `rake resque:scheduler`

* Almeno una istanza del processore servizi Rails con il comando `rake resque:work` 

* Server Faye  (RealTime publisher)

* Redis (database noSQL per cache e code)

* Postgres  (database)