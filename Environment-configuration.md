Installare una qualsiasi versione di Linux sulla propria macchina.
 
_La guida è basata su Airesis 4.0.6 e farà riferimento ad Ubuntu 14.04 (una distribuzione Debian Based) e quindi alcuni comandi potrebbero non essere presenti o diversi in distribuzioni non derivate da debian._

Aggiornare l’ambiente tramite il comando

* `sudo apt-get update && sudo apt-get upgrade`

## 1. Installare Ruby
* Per installare Ruby si utilizza rvm e deve essere digitato il seguente comando unico (o separati)

 `sudo apt-get install curl && \curl -L https://get.rvm.io | bash && source ~/.rvm/scripts/rvm`

* rvm installerà le dipendenze necessarie con il comando
`rvm requirements`

* installare Ruby 2.1.0
`rvm install 2.1.0`

* definire Ruby 2.1.0 la versione di default del sistema
 
 `rvm use 2.1.0 --default`

* al termine dare il comando
`ruby -v`
per verificare la corretta installazione.

## 2. Installare Rubygems
* `rvm rubygems current`

## 3. Installare Rails
* `gem install rails`
l'operazione impiegherà un po’ di tempo. Pazientare.

## 4. Installare PostgreSQL 9.3
* `sudo apt-get install postgresql postgresql-contrib`

* modificare la password dell’utente postgres con i seguenti comandi

 `sudo -u postgres psql template1`
 
 `ALTER USER postgres with password 'your_password';`
 
 (cambiare **_your_password_** con la password che volete inserire)

 `\q`

* aprire il file "pg_hba.conf" con il comando

 `sudo nano /etc/postgresql/9.3/main/pg_hba.conf`

 e modificare la riga _**local all postgres peer**_ con _**local all postgres md5**_

 salvate la modifica con `Ctrl+O` e poi `Invio`. Infine uscite con `Ctrl+X`

* riavviare PostgreSQL
`sudo service postgresql restart`

## 5. Installare Redis IO
* E' indispensabile installare anche Redis IO. La procedura è la seguente:

 `sudo apt-get install redis-server`

## 6. Consigliati: RubyMine & pgAdmin
È consigliato utilizzare RubyMine invece del normale terminale per l'installazione,l'avvio e la gestione di Airesis e pgAdmin per la gestione dei database di PostgreSQL.

* Per utilizzare RubyMine è necessario installare OpenJDK
`sudo apt-get install openjdk-7-jre`

* Scaricare [RubyMine](http://www.jetbrains.com/ruby/download/) 

* Estrarre utilizzando il comando `tar xfz RubyMine-6.3.3.tar.gz`

* Avviare `rubymine.sh` dalla sotto-cartella bin

* Per installare pgAdmin
`sudo apt-get install pgadmin3`