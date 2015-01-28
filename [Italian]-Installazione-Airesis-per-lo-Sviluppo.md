Questa guida spiega come installare Airesis in locale. Nella fase di sviluppo è possibile apportare modifiche (grafiche o altro...) alla propria folk prima dell'utilizzo nella modalità produzione, oppure, supportare il team nello sviluppo del software.
 
_Questa guida è basata su **Airesis v. 4.0.15** e farà riferimento ad **Ubuntu 14.04 64-bit** (una distribuzione Debian Based) installata in **locale**. Alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

Aggiornare l’ambiente tramite il comando

> sudo apt-get update && sudo apt-get upgrade

## 1. Installare Ruby
* Per installare Ruby si utilizza rvm, che può essere installato/richiamato con il seguente comando

> sudo apt-get install curl && \curl -L https://get.rvm.io | bash && source ~/.rvm/scripts/rvm

* installare Ruby 2.1.0

> rvm install 2.1.0

* definire Ruby 2.1.0 la versione di default del sistema
 
> rvm use 2.1.0 --default

* al termine verificare la corretta installazione con il comando

> ruby -v

## 2. Installare PostgreSQL 9.3

> sudo apt-get install postgresql postgresql-contrib

* entrare in template1 con il comando

> sudo -u postgres psql template1

* modificare la password dell’utente postgres con il seguente comando
 
> ALTER USER postgres with password 'your_password';
 
 (cambiare **_your_password_** con la password che volete inserire)

* salvare la modifica con il comando

> \q

* installare il pacchetto _nano_ con il comando

> sudo apt-get install nano

* aprire il file "pg_hba.conf" con il comando

> sudo nano /etc/postgresql/9.3/main/pg_hba.conf

 e modificare la riga _**local all postgres peer**_ con _**local all postgres md5**_

 salvate la modifica con `Ctrl+O` e poi `Invio`. Infine uscite con `Ctrl+X`

* riavviare PostgreSQL

> sudo service postgresql restart

## 3. Installare Redis IO
* E' indispensabile installare anche Redis IO. Il comando è il seguente:

> sudo apt-get install redis-server

## 4. Facoltativo: pgAdmin
È consigliato utilizzare pgAdmin per la gestione dei database PostgreSQL di Airesis.

* Per installare pgAdmin

> sudo apt-get install pgadmin3

* Per la connessione ai database:

 Nome: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _la password che avete inserito in PostgreSQL_

##5. Scaricare coorasse/Airesis da Git

* Installare Git con il comando 

> sudo apt-get install git

Scaricare coorasse/Airesis dal repository pubblico ufficiale:

> git clone git://github.com/coorasse/Airesis.git

##6. Configurare l’applicazione
* rinominare il file `database.example.yml` in `database.yml` 

In questo file è possibile modificare il nome utente e la password dei database di Airesis.

**Attenzione:** le password dei database di Airesis devono coincidere con le password di PostgreSQL installato precedentemente.

* rinominare il file `application.example.yml` in `application.yml` 

In questo file sono inserite le costanti necessarie per il funzionamento di Airesis.
Potete consultare anche questa guida dettagliata: [Come configurare "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-%22application.xml%22)

* rinominare il file `paypal.example.yml` in `paypal.yml` 

In questo file è possibile aggiungere i dati per le donazioni attraverso il servizio PayPal.

* configurare `config/initializer/constants.rb`

In questo file viene riportato il sito web utilizzato per la conferma email durante il processo di registrazione ad Airesis. Inoltre è possibile modificare alcune costanti principali.

##7. Installazione e primo avvio di Airesis in Sviluppo
* Impostate il terminale nella locazione della cartella del vostro Airesis (Esempio. `cd Airesis`)

* Installare il Bundler con il comando

> gem install bundler

* Installare i pacchetti _libpq-dev_, _libqt4-dev_ e _imagemagick_ con il comando

> sudo apt-get install libpq-dev libqt4-dev imagemagick

* Installare le gemme necessarie con il comando

> DEBUG=1 bundle install

l'operazione impiegherà un po’ di tempo. Pazientare.

* Lanciare l'installazione di Airesis tramite il comando (verrà popolato il database)

> rake db:setup

* Creare la cartella _Airesis/private/elfinder_ con il comando

> mkdir -p private/elfinder

* Inizializzare l’applicazione con il comando

> rails s

L’applicazione sarà ora avviata e raggiungibile all'indirizzo [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

Per chiudere Airesis basta premere contemporaneamente `Ctrl+C` nel terminale.

Aprire un secondo terminale ed eseguire i seguenti servizi:

* SOLR (indicizzatore contenuti) con il comando 

Per avviarlo: 

> rake sunspot:solr:start

Per fermarlo: 

> rake sunspot:solr:stop
  
Attenzione: SOLR necessita di Java per avviarsi, se non è installato è possibile farlo con i comandi `sudo apt-add-repository ppa:webupd8team/java` `sudo apt-get update` `sudo apt-get install oracle-java8-installer`

* Avviare Sidekiq con il comando 

> sidekiq