Questa guida spiega come configurare e installare Airesis su un proprio server.

_La guida è basata su **Airesis v. 4.1.0.1** e farà riferimento ad una **VPS** basata su **Ubuntu Server 14.10 64-bit**  (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

Installare Airesis non è mai stato più facile! Nella fase di sviluppo è possibile apportare modifiche (grafiche o altro...) alla propria folk prima dell'utilizzo nella modalità produzione, oppure, supportare il team nello sviluppo del software.
 
_Questa guida è testata su **Ubuntu Server 14.10 64-bit** e basata su **Airesis v. 4.2.0**._


## 1. Configurare la VPS
### 1.1 Creare un nuovo utente
* Creare un nuovo utente con il comando

> adduser _nomeutente_

* Concedere i permessi sudo all'utente creato

> sudo adduser _nomeutente_ sudo

* Disconnettere root

> logout

* Accedere con l'utente appena creato

### 1.2 Installare interfaccia grafica minimale
Alcune VPS non hanno l'interfaccia grafica installata. Questo passaggio vi permette di poterla facilmente installare per poter gestire il database PostgresSQL da PgAdmin, o gestire più facilmente i file di Airesis.

* Aggiornare Ubuntu Server

> sudo apt-get update && sudo apt-get upgrade

* Installare x2go server

> sudo apt-get install software-properties-common

> sudo apt-add-repository ppa:x2go/stable

Premete `Invio` per aggiungere la repository.

> sudo apt-get update 

> sudo apt-get install x2goserver x2goserver-xsession

* Installare interfaccia grafica minimale

> sudo apt-get install xfce4

* Riavviare il server

> sudo reboot

A questo punto, il server VPS è accessibile da interfaccia grafica.

* Configurare x2go client sul computer

Una volta scaricato e aperto il client x2go sul computer da cui si vuole accedere al server, creare una nuova sessione e configurare in questo modo

`host: indirizzo del server`

`login: nome utente`

`porta SSH: 22`

`session type: XFCE`

A questo punto avviare ed inserire la password del vostro utente per accedere.

### 1.3 [Facoltativo] Strumenti aggiuntivi
* Installare il terminale Tilda

Il terminale di base di XFCE non vi permette di eseguire alcune funzioni (come copia e incolla).

> sudo apt-get install tilda

* Installare Thunar

Thunar è un file manager che vi permetterà di poter comprimere ed estrarre archivi su XFCE facilmente.

> sudo apt-get install thunar-archive-plugin

## 2. Configurare i requisiti di Airesis
### 2.1 Installare RVM
* Per installare Ruby si utilizza rvm, che può essere installato/richiamato con il seguente comando

> sudo apt-get install curl 

> gpg --keyserver hkp://keys.gnupg.net --recv-keys D39DC0E3

> \curl -sSL https://get.rvm.io | bash -s stable

> source ~/.rvm/scripts/rvm

### 2.2 Installare Ruby
* installare Ruby 2.1.0

> rvm install 2.1.0

* definire Ruby 2.1.0 la versione di default del sistema
 
> rvm use 2.1.0 --default

* al termine verificare la corretta installazione con il comando

> ruby -v

### 2.2 Installare PostgreSQL 9.4 & pgAdmin
Scaricare il pacchetto necessario da [questo](http://www.enterprisedb.com/products-services-training/pgdownload) indirizzo. L'installazione includerà automaticamente anche pgAdmin.

Per installarlo recarsi con il terminale nella locazione del file concedere i permessi con il comando `chmod +x nome-file.run` ed in seguito aprirlo con il comando `sudo ./nome-file.run`.

### 2.3 Configurazione pgAdmin
Con pgAdmin è possibile gestire facilmente i database PostgreSQL di Airesis tramite l'interfaccia grafica.

* Per la connessione ai database:

 Nome: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _la password che avete inserito in PostgreSQL_

### 2.4 Installare Redis IO
* E' indispensabile installare anche Redis IO. Il comando è il seguente:

> sudo apt-get install redis-server

## 3. Installare Airesis in Produzione
### 3.1 Scaricare coorasse/Airesis da Git

* Installare Git con il comando 

> sudo apt-get install git

Scaricare Airesis dal repository pubblico, oppure dal proprio repository

> git clone git://github.com/coorasse/Airesis.git

### 3.2 Configurare l’applicazione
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

### 3.3 Avviare Airesis in Produzione
* Impostate il terminale nella locazione della cartella del vostro Airesis (Esempio. `cd Airesis`)

* Installare il Bundler con il comando

> gem install bundler

* Installare i pacchetti _libpq-dev_, _libqt4-dev_ e _imagemagick_ con il comando

> sudo apt-get install libpq-dev libqt4-dev imagemagick

* Installare le gemme necessarie con il comando

> DEBUG=1 bundle install

l'operazione impiegherà un po’ di tempo. Pazientare.

* Installare il database _airesis_production_

> rake db:setup RAILS_ENV=production

* Creare la cartella Airesis/private/elfinder con il comando

> mkdir -p private/elfinder

* Compilare gli assets necessari per la modalità produzione

> rvmsudo rake assets:precompile RAILS_ENV=production

l'operazione impiegherà un po’ di tempo. Pazientare.

Attenzione: Per ricompilarli una seconda volta, bisogna prima cancellare quelli vecchi usando il comando `rvmsudo rake assets:clobber`.

* Aprire il file Airesis/config/environments/production.rb e modificare così

`config.serve_static_assets = true`

* Avviare Airesis in modalità Produzione sulla porta 80

> rvmsudo rails s -p 80 -e production

* I comandi per avviare SORL in modalità produzione sono

Per avviarlo: 

> rvmsudo rake sunspot:solr:start RAILS_ENV=production

Per fermarlo: 

> rvmsudo rake sunspot:solr:stop RAILS_ENV=production

Attenzione: SOLR necessita di Java per avviarsi, se non è installato è possibile farlo con il comando `sudo apt-get install openjdk-8-jdk`

* Avviare Sidekiq in modalità produzione con il comando

> rvmsudo sidekiq -e production

-------------------------------------------------------------------------------------
## 4. [Avviare Airesis in HTTPS con SSL](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-avviare-Airesis-in-HTTPS-con-SSL)
-------------------------------------------------------------------------------------
## 5. Suggerimenti
### 5.1 Problema di indicizzazione contenuti
Se durante l'utilizzo di Airesis, notate che le vostre proposte, blogs, gruppi, non vengono correttamente indicizzati nelle rispettive categorie procedete in questo modo

1.) Disattivare momentaneamente Sidekiq con `Ctrl+C`

2.) In una nuovo terminale dalla cartella di Airesis lanciare il comando `rvmsudo rake sunspot:solr:reindex RAILS_ENV=production`

3.) Riattivate Sidekiq

### 5.2 Problema di apertura del database in PgAdmin
Se non riuscite ad accedere ai database di Airesis tramite PgAdmin vi basta riavviare PostgreSQL con il comando `sudo service postgresql restart` 

### 5.3 Problema di avvio Sidekiq in Redis
Se non riuscite ad avviare Sidekiq poiché il server Redis risulta già avviato, vi basta riavviarlo con il comando `sudo service redis-server restart`