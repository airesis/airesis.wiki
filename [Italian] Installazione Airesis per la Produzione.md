**Attenzione:** Assicuratevi di aver completato la guida [Environment configuration](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Environment-configuration) prima di procedere con l'installazione di Airesis.

_La guida è basata su Airesis v. 4.0.6 e farà riferimento ad Ubuntu 14.04 (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

##1 - Sostituire Ruby

* installare Ruby 2.1.5

 `rvm install 2.1.5`

* definire Ruby 2.1.5 la versione di default del sistema
 
 `rvm use 2.1.5 --default`

* al termine verificare la corretta installazione con il comando

 `ruby -v`

##2 - Scaricare Yachtsman/Airesis/docker

Scaricare Yachtsman/Airesis/docker che trovate al seguente indirizzo:

* `[https://github.com/Yachtsman/Airesis/tree/docker](https://github.com/Yachtsman/Airesis/tree/docker)`

##3 - Configurare l’applicazione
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

##4 - Configurazione per la produzione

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

* 



sudo nano /etc/default/docker


sudo fig -p airesis build