Installare una qualsiasi versione di Linux sulla propria macchina.
 
_Questa guida è basata su **Airesis v. 4.0.13** e farà riferimento ad **Ubuntu 14.04 64-bit** (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

Aggiornare l’ambiente tramite il comando

> sudo apt-get update && sudo apt-get upgrade

## 1. Installare Ruby
* Per installare Ruby si utilizza rvm, che può essere installato/richiamato con il seguente comando

> sudo apt-get install curl 

>  \curl -L https://get.rvm.io | bash 

Attenzione: Se a questo punto si riceve questo errore `WARNING you are missing dev/fd` utilizzate il seguente comando 

> ln -sf /proc/self/fd dev/fd

>  source ~/.rvm/scripts/rvm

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

## 5. [Installa Airesis](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Installazione-Airesis)