Questa guida spiega come installare Airesis in locale. Nella fase di sviluppo è possibile apportare modifiche (grafiche o altro...) alla propria folk prima dell'utilizzo nella modalità produzione, oppure, supportare il team nello sviluppo del software.
 
_Questa guida è basata su **Airesis v. 4.0.16** e farà riferimento ad **Ubuntu Desktop 14.04 64-bit** (una distribuzione Debian Based). Alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

## 1. Configurare i requisiti di Airesis
### 1.1 Aggiornare l’ambiente tramite il comando

> sudo apt-get update && sudo apt-get upgrade

### 1.2 Installare RVM
* RVM, può essere installato/richiamato con i seguenti comandi

> sudo apt-get install curl 

> gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

> \curl -sSL https://get.rvm.io | bash -s stable 

> source ~/.rvm/scripts/rvm

### 1.3 Installare Ruby
* installare Ruby 2.1.0

> rvm install 2.1.0

* definire Ruby 2.1.0 la versione di default del sistema
 
> rvm use 2.1.0 --default

* al termine verificare la corretta installazione con il comando

> ruby -v

### 1.3 Installare PostgreSQL 9.3
* installarlo con il comando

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

### 1.4 Installare Redis IO
* E' indispensabile installare anche Redis IO. Il comando è il seguente:

> sudo apt-get install redis-server

### 1.5 pgAdmin
Con pgAdmin è possibile gestire facilmente i database PostgreSQL di Airesis tramite l'interfaccia grafica.

* Per installare pgAdmin

> sudo apt-get install pgadmin3

* Per la connessione ai database:

 Nome: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _la password che avete inserito in PostgreSQL_

## 2. Installare Airesis in Sviluppo
### 2.1 Scaricare coorasse/Airesis da Git

* Installare Git con il comando 

> sudo apt-get install git

Scaricare Airesis dal repository pubblico

> git clone git://github.com/coorasse/Airesis.git

### 2.2 Configurare l’applicazione
* rinominare il file `database.example.yml` in `database.yml` 

In questo file è possibile modificare il nome utente e la password dei database di Airesis.

**Attenzione:** le password dei database di Airesis devono coincidere con le password di PostgreSQL installato precedentemente.

* rinominare il file `application.example.yml` in `application.yml` 

In questo file sono inserite le costanti necessarie per il funzionamento di Airesis.
Potete consultare anche questa guida dettagliata: [Come configurare "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-%22application.xml%22)

* rinominare il file `paypal.example.yml` in `paypal.yml` 

In questo file è possibile aggiungere i dati per le donazioni attraverso il servizio PayPal.

* configurare `config/initializer/constants.rb`

È possibile modificare alcune costanti principali.

### 2.3 Installazione e primo avvio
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

* Avviare Airesis in modalità Sviluppo (development) sulla porta 3000

> rails s

L’applicazione sarà ora avviata e raggiungibile all'indirizzo [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

Per chiudere Airesis basta premere contemporaneamente `Ctrl+C` nel terminale.

Aprire un secondo terminale ed eseguire i seguenti servizi:

* SOLR (indicizzatore contenuti) con il comando 

Per avviarlo: 

> rake sunspot:solr:start

Per fermarlo: 

> rake sunspot:solr:stop
  
Attenzione: SOLR necessita di Java per avviarsi, se non è installato è possibile farlo con il comando `sudo apt-get install openjdk-7-jdk`

* Avviare Sidekiq con il comando 

> sidekiq

Per chiudere Sidekiq basta premere contemporaneamente `Ctrl+C` nel terminale.

-------------------------------------------------------------------------------------
## 3. Suggerimenti
### 3.1 Problema di indicizzazione contenuti
Se durante l'utilizzo di Airesis, notate che le vostre proposte, blogs, gruppi, non vengono correttamente indicizzati nelle rispettive categorie procedete in questo modo

1.) Disattivare momentaneamente Sidekiq con `Ctrl+C`

2.) In una nuovo terminale dalla cartella di Airesis lanciare il comando `rake sunspot:solr:reindex`

3.) Riattivate Sidekiq

### 3.2 Problema di apertura del database in PgAdmin
Se non riuscite ad accedere ai database di Airesis tramite PgAdmin vi basta riavviare PostgreSQL con il comando `sudo service postgresql restart` 

### 3.3 Problema di avvio Sideqik in Redis
Se non riuscite ad avviare Sidekiq poiché il server Redis risulta già avviato, vi basta riavviarlo con il comando `sudo service redis-server restart`