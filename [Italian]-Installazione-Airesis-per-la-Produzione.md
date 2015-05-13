Installare Airesis non è mai stato più facile! Con la modalità produzione il vostro Airesis è pronto per andare Online ed essere aperto al pubblico!
 
_Questa guida è testata su una VPS con **Ubuntu Server 14.10 64-bit**, ed basata su **Airesis v. 4.2.0**._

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

## 2. Installazione
* Prima di tutto è necessario installare ed eseguire un primo avvio di Airesis in modalità sviluppo. Per farlo seguire [questa](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Installazione-veloce-di-Airesis-4-(modalit%C3%A0-sviluppo)) guida.

* * Scaricare lo script di installazione in modalità sviluppo da [questo](https://drive.google.com/file/d/0B9GQUJ2Qzr5IWTBnakx0c0VjaDQ/view?usp=sharing) indirizzo.

* Concedere i permessi di esecuzione con il comando `chmod +x setup-dev_airesis4-IT.sh`

* Avviare lo script con il comando `sudo ./setup-dev_airesis4-IT.sh`.

* Pazientare l'installazione durerà circa 30 minuti ed installarà tutti i requisiti necessari.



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