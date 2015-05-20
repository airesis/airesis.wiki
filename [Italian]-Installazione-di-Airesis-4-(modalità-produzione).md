Installare Airesis non è mai stato più facile! Con la modalità produzione il vostro Airesis è pronto per andare Online ed essere aperto al pubblico!
 
_Questa guida è testata su una VPS con **Ubuntu Server 14.10 64-bit**, ed basata su **Airesis v. 4.2.0**._

## 1. Configurare la VPS
###1.1 Creare un nuovo utente
* Creare un nuovo utente con il comando

> adduser nomeutente

* Concedere i permessi sudo all'utente creato

> sudo adduser nomeutente sudo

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
* Prima di tutto è necessario installare ed eseguire un primo avvio di Airesis in modalità sviluppo. Per farlo seguire [questa](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Installazione-di-Airesis-4-(modalit%C3%A0-sviluppo)) guida.

* Scaricare lo script di installazione in modalità produzione da [QUESTO](https://drive.google.com/file/d/0B9GQUJ2Qzr5IWmpkM05EMS1CaXc/view?usp=sharing) indirizzo.

* Concedere i permessi di esecuzione con il comando

> chmod +x setup-prd_airesis4IT.sh

* Avviare lo script con il comando

> sudo ./setup-prd_airesis4IT.sh

* Pazientare l'installazione durerà circa 15 minuti ed installerà tutti i requisiti necessari.

* Una volta che l'installazione sarà terminata, sarà necessario configurare i vostri certificati ssl, poiché Airesis utilizza il protocollo https.

* Creare la vostra key pubblica ed il vostro certificato Web Server SSL per il vostro dominio. Potete ottenerne uno gratis attraverso [StartSSL](https://www.startssl.com/) 

* Inserire tutti i file necessari nella cartella `Airesis/ssl`

* Aprire il terminale ed avviare Airesis sulla porta 443 con il comando `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Attenzione:** sostituire `ssl.key` ed `ssl.crt` con con i nomi corretti della vostra key ed il vostro certificato.

**Attenzione:** la porta standard per `https` è `443`.

* A questo punto bisogna impostare l'URL redirect del vostro sito da `http` in `https`, ciò è possibile farlo attraverso i DNS del vostro dominio. Oppure è possibile utilizzare il servizio [Cloudflare](https://www.cloudflare.com/) per poter utilizzare l'URL Forwarding.

* Infine avvia i sotto-processi di Airesis usando gli stessi comandi della modalità sviluppo riportati anche qui sotto.

## 3. Richiamare RVM
Ogni volta che si utilizza una nuova istanza del terminale per avviare Airesis o i suoi processi, eseguire prima il seguente comando

> source /etc/profile.d/rvm.sh

### 4. Comandi dei processi
* Comandi SOLR (indicizzatore contenuti):

Per avviarlo: 

> rvmsudo rake sunspot:solr:start RAILS_ENV=production

Per fermarlo: 

> rvmsudo rake sunspot:solr:stop RAILS_ENV=production

* Comandi Sidekiq

Per avviarlo: 

> rvmsudo sidekiq -e production

-------------------------------------------------------------------------------------
## 5. Suggerimenti
### 5.1 Ottenere permessi di scrittura per Airesis
Per poter ottenere i permessi di scrittura, e poter modificare le cartelle ed i file di Airesis utilizzare il seguente comando

> sudo chmod -R 777 Airesis

### 5.2 Cancellare assets pubblici
Per cancellare gli assets pubblici, utilizzare il seguente comando

> rvm rake assets:clobber

### 5.3 Problema di indicizzazione contenuti
Se durante l'utilizzo di Airesis, notate che le vostre proposte, blogs, gruppi, non vengono correttamente indicizzati nelle rispettive categorie procedete in questo modo

1.) Disattivare momentaneamente Sidekiq con `Ctrl+C`

2.) In una nuovo terminale dalla cartella di Airesis lanciare il comando

> rvmsudo rake sunspot:solr:reindex RAILS_ENV=production

3.) Riattivate Sidekiq

### 5.4 Problema di apertura del database in PgAdmin
Se non riuscite ad accedere ai database di Airesis tramite PgAdmin vi basta riavviare PostgreSQL con il comando 

> sudo service postgresql restart

### 5.5 Problema di avvio Sidekiq in Redis
Se non riuscite ad avviare Sidekiq poiché il server Redis risulta già avviato, vi basta riavviarlo con il comando 

> sudo service redis-server restart