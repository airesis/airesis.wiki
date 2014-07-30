Installare una qualsiasi versione di Linux sulla propria macchina. La guida farà riferimento ad una distribuzione Debian Based e quindi alcuni comandi potrebbero non essere presenti in distribuzioni non derivate da debian.

Aggiornare l’ambiente tramite il comando

* `sudo apt-get update && sudo apt-get upgrade`

## 1. Installare Ruby
* Per installare Ruby si utilizza rvm e devono essere digitati i seguenti comandi
`sudo apt-get install curl`
`\curl -L https://get.rvm.io | bash -s stable`
`source ~/.rvm/scripts/rvm`

* rvm installerà le dipendenze necessarie con il comando
`rvm requirements`

* installare Ruby 1.9.3
`rvm install 1.9.3`

* definire Ruby 1.9.3 la versione di default del sistema
`rvm use 1.9.3 --default`

* al termine dare il comando
`ruby -v`
per verificare la corretta installazione.

## 2. Installare Rubygems
* `rvm rubygems current`

## 3. Installare Rails
* `gem install rails`
l'operazione impiegherà un po’ di tempo. Pazientare.

## 4. Installare PostgreSQL 9.1
* `sudo apt-get install postgresql-9.1`

Attenzione: la versione 9.1 di postgresql è disponibile per Ubuntu 12, ma non è disponibile per ubuntu 10 e 14.

* modificare la password dell’utente postgres con
`sudo -u postgres psql template1`
`ALTER USER postgres with encrypted password 'your_password';`
`\q`

* aprire il file
`sudo nano /etc/postgresql/9.1/main/pg_hba.conf`

e modificare la riga
`local all postgres peer`
con
`local all postgres md5`

salvate con `Ctrl+O` e poi `Invio`. Infine uscite con `Ctrl+X`

* riavviare postgres
`sudo service postgresql restart`

## 5. Installare Redis IO
* E' indispensabile installare anche Redis IO. La procedura è la seguente:
`sudo apt-get install redis-server`

## 6. Strumenti Aggiuntivi: RubyMine & pgAdmin
È consigliato utilizzare RubyMine invece del normale terminale per l'installazione,l'avvio e la gestione di Airesis e pgAdmin per la gestione dei database di PostgreSQL.

* Per utilizzare RubyMine è necessario installare OpenJDK
`sudo apt-get install openjdk-7-jre`

* Scaricare RubyMine da [http://www.jetbrains.com/ruby/download/](http://www.jetbrains.com/ruby/download/)

* Estrarre utilizzando il comando `tar xfz RubyMine-6.3.3.tar.gz`

* Avviare `rubymine.sh` dalla sotto-cartella bin

* Per installare pgAdmin
`sudo apt-get install pgadmin3`