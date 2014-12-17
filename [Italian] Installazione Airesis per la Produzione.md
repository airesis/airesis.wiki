**Attenzione:** Assicuratevi di aver completato la guida [Environment configuration](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Environment-configuration) prima di procedere con l'installazione di Airesis.

_La guida è basata su **Airesis v. 4.0.13.1** e farà riferimento ad **Ubuntu 14.04 64-bit** (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

##1 - Scaricare coorasse/Airesis da Git

* Installare Git con il comando 

> sudo apt-get install git

##2 - Sostituire Ruby
* Per installare Ruby si utilizza rvm, che può essere installato/richiamato con il seguente comando

> sudo apt-get install curl && \curl -L https://get.rvm.io | bash && source ~/.rvm/scripts/rvm

* installare Ruby 2.1.5

> rvm install 2.1.5

* definire Ruby 2.1.5 la versione di default del sistema
 
> rvm use 2.1.5 --default

* al termine verificare la corretta installazione con il comando

> ruby -v

##3 - Scaricare Yachtsman/Airesis/docker

Scaricare Yachtsman/Airesis/docker che trovate al seguente indirizzo:

* [https://github.com/Yachtsman/Airesis/tree/docker](https://github.com/Yachtsman/Airesis/tree/docker)

##4 - Configurare l’applicazione
Configurare l’applicazione modificando i seguenti file:

* `database.yml`
rinominare il file "database.example.yml" in "database.yml" 

Qui puoi modificare utente e password dei database di Airesis.

**Attenzione:** le password dei database di Airesis devono coincidere con le password di PostgreSQL installato precedentemente.

* `application.yml`
rinominare il file "application.example.yml" in "application.yml" 

Qui puoi compilare le costanti necessarie per i vari servizi di IdentityProvider (se utilizzati), GoogleMaps e Recaptcha. 

Potete consultare anche questa guida dettagliata: [Guida "application.xml"](https://github.com/coorasse/Airesis/wiki/Come-configurare-%22application.xml%22)

* `paypal.yml`
rinominare il file "paypal.example.yml" in "paypal.yml" 

Qui puoi aggiungere i dati per il servizio PayPal.

**Facoltativi:**
* `production.rb`
impostare la url del sito

* `config/initializer/resque.rb`
per la connessione con Redis.IO

* `config/initializer/constants.rb`
website name and contact email addresses

* `config/initializers/maktoub.rb`
per il layout e le impostazioni delle email

##5 - Eseguire il primo avvio di Airesis

È fondamentale eseguire il primo avvio di Airesis nella modalità Sviluppo, affinchè si crei la cartella **tmp** all'interno del vostro Airesis.

* Impostate il terminale nella locazione della cartella del vostro Airesis (Esempio. `cd Airesis`)

* Installare il Bundler con il comando

> gem install bundler

* Installare i pacchetti _libpq-dev_ e _libqt4-dev_ necessari per le gemme con il comando

> sudo apt-get install libpq-dev libqt4-dev 

* Installare le gemme necessarie con il comando

> DEBUG=1 bundle install

* Lanciare l'installazione di Airesis tramite il comando (verrà popolato il database)

> rake db:setup

* Inizializzare l’applicazione con il comando

> rails s

* Aprite un altro terminale e lanciate Sidekiq (in modo che genera i file) con il comando:
 
> sidekiq

* A questo punto terminare sia Sidekiq, sia Airesis in entrambi i terminali con la combinazione:
 `Ctrl+C`

##6 - Configurazione per la produzione

* Modificare il file config/database.yml nella sezione _production_ in questo modo:

```
production:
  adapter: postgresql
  encoding: unicode
  database: airesis_production
  pool: 5
  username: postgres
  password: 
  host: db
  port: 5432
```

* Modificare il file config/application.yml nella sezione _REDIS_URL_ in questo modo:

```
REDIS_URL: "redis://redis:6379/12"
```

##7 - Installare Docker
Eseguire in ordine i seguenti comandi:

* aggiornare con il comando

> sudo apt-get update`

* installare l'ultima versione del docker

> sudo apt-get install docker.io

* abilitare la scheda di completamento del docker

> source /etc/bash_completion.d/docker.io

* aggiornare di nuovo

> sudo apt-get update

* installare _apt-transport-https_ con il comando

> sudo apt-get install apt-transport-https

* aggiungere la chiave della Docker repository 

> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9

* aggiungere la repository del Docker

> sudo sh -c "echo deb https://get.docker.com/ubuntu docker main\ > /etc/apt/sources.list.d/docker.list"

* aggiornare di nuovo

> sudo apt-get update

* installare _**lxc-docker-1.4.1**_ con il comando

> sudo apt-get install lxc-docker-1.4.1

* verificare che funzioni tutto con il comando

> sudo docker run -i -t ubuntu /bin/bash

* infine uscire dal _root_ digitando

> exit

##8 - Installare Pip
* Installare Pip con il seguente comando

> sudo apt-get install python-pip python-dev

##9 - Installare Fig
* Installare Fig con il seguente comando

> sudo pip install -U fig

##10 - Avviare Airesis in modalità Produzione
Lanciate dalla directory del vostro Airesis i tre seguenti comandi:

* Il primo comando installerà tutte le componenti necessarie per eseguire Airesis in produzione

> sudo fig -p airesis build

l'operazione impiegherà circa 40 minuti. Pazientare.

* Il secondo comando costruirà il database _airesis_production_

> sudo fig -p airesis run web rake db:setup

l'operazione impiegherà circa 40 minuti. Pazientare.
 
 `sudo fig -p airesis up`