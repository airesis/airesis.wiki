**Attenzione:** Assicuratevi di aver completato la guida [Configurazione ambiente](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Configurazione-ambiente) prima di procedere con l'installazione di Airesis.

_La guida è basata su **Airesis v. 4.0.13** e farà riferimento ad **Ubuntu 14.04 64-bit** (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

##1. Scaricare coorasse/Airesis da Git

* Installare Git con il comando 

> sudo apt-get install git

Scaricare coorasse/Airesis dal repository pubblico ufficiale:

> git clone git://github.com/coorasse/Airesis.git

##2. Configurare l’applicazione
Configurare l’applicazione modificando i seguenti file:

* rinominare il file `database.example.yml` in `database.yml` 

Qui puoi modificare utente e password dei database di Airesis.

**Attenzione:** le password dei database di Airesis devono coincidere con le password di PostgreSQL installato precedentemente.

* rinominare il file `application.example.yml` in `application.yml` 

Qui puoi compilare le costanti necessarie per i vari servizi di IdentityProvider (se utilizzati), GoogleMaps e Recaptcha. 

Potete consultare anche questa guida dettagliata: [Come configurare "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-%22application.xml%22)

* rinominare il file `paypal.example.yml` in `paypal.yml` 

Qui puoi aggiungere i dati per il servizio PayPal.

**Facoltativi:**
* `production.rb`
impostare la url del sito

* `config/initializer/resque.rb`
per la connessione con Redis.IO

* `config/initializer/constants.rb`
l'indirizzo del vostro dominio (viene utilizzato per generare i codici di conferma registrazione)

##3. Installazione e primo avvio di Airesis in Sviluppo
* Impostate il terminale nella locazione della cartella del vostro Airesis (Esempio. `cd Airesis`)

* Installare il Bundler con il comando

> gem install bundler

* Installare i pacchetti _libpq-dev_ e _libqt4-dev_ _imagemagick_ necessari per le gemme con il comando

> sudo apt-get install libpq-dev libqt4-dev imagemagick

* Installare le gemme necessarie con il comando

> DEBUG=1 bundle install

l'operazione impiegherà un po’ di tempo. Pazientare.

* Lanciare l'installazione di Airesis tramite il comando (verrà popolato il database)

> rake db:setup

* Aggiungere la cartella _Airesis/private/elfinder_ con il comando

> mkdir -p private/elfinder

* Inizializzare l’applicazione con il comando

> rails s

Per chiudere Airesis basta premere contemporaneamente `Ctrl+C` nel terminale.

L’applicazione sarà ora avviata e raggiungibile all'indirizzo [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

Aprire un secondo terminale ed eseguire i seguenti servizi:

* SOLR (indicizzatore contenuti) con il comando 

Per avviarlo: 

> rake sunspot:solr:start

Per fermarlo: 

> rake sunspot:solr:stop
  
Attenzione: SOLR necessita di Java per avviarsi, se non è installato è possibile farlo con i comandi `sudo apt-add-repository ppa:webupd8team/java` `sudo apt-get update` `sudo apt-get install oracle-java8-installer`

* Avviare Sidekiq con il comando 

> sidekiq

##4. Avviare Airesis in Produzione
Dopo aver configurato Airesis in modalità Sviluppo, è possibile passare alla modalità Produzione, necessaria per l'utilizzo di Airesis su un proprio server.

* Compilare gli assets necessari per la modalità produzione

> rake assets:precompile RAILS_ENV=production

l'operazione impiegherà un po’ di tempo. Pazientare.

Attenzione: Per ricompilarli una seconda volta, bisogna prima cancellare quelli vecchi usando il comando `rake assets:clobber`.

* Installare il database _airesis_production_

> rake db:setup RAILS_ENV=production

* Aprire il file Airesis/config/environments/production.rb e modificare così

`config.serve_static_assets = true`

* Avviare Airesis in modalità Produzione

> rails s -e production

* Aprire il file Airesis/config/sunspot.yml e modificare la path della sezione _production_ da `path: /solr/production` a `path: /solr/default`

* I comandi per avviare SORL in modalità produzione sono

Per avviarlo: 

> rake sunspot:solr:start RAILS_ENV=production

Per fermarlo: 

> rake sunspot:solr:stop RAILS_ENV=production

* Avviare Sidekiq con il comando

> sidekiq