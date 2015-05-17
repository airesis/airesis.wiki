Installare Airesis non è mai stato più facile! Nella modalità sviluppo è possibile apportare modifiche (grafiche o altro...) alla propria folk prima dell'utilizzo nella modalità produzione, oppure, supportare il team nello sviluppo del software.
 
_Questa guida è testata su **Ubuntu Desktop 14.10 64-bit** e **Ubuntu Desktop 15.04 64-bit**, ed è basata su **Airesis v. 4.2.0**._

### 1. Installazione
* Scaricare lo script di installazione in modalità sviluppo da [questo](https://drive.google.com/file/d/0B9GQUJ2Qzr5Ic0Vfa3RySFB5WXM/view?usp=sharing) indirizzo.

* Concedere i permessi di esecuzione con il comando

> chmod +x setup-dev_airesis4IT.sh

* Avviare lo script con il comando

> sudo ./setup-dev_airesis4IT.sh

* Pazientare l'installazione durerà circa 30 minuti ed installerà tutti i requisiti necessari.

* Una volta che l'installazione sarà terminata l’applicazione sarà avviata e raggiungibile all'indirizzo [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

* L'ultimo passo è avviare i processi SOLR e Sidekiq attraverso una nuova istanza del terminale posizionato nella locazione di Airesis. Di seguito i comandi:

### 2. Richiamare RVM
Ogni volta che si utilizza una nuova istanza del terminale per avviare Airesis o i suoi processi eseguire prima i due seguenti comandi

> \curl -sSL https://get.rvm.io | bash -s stable 

> source $HOME/.rvm/scripts/rvm

### 3. Comandi
* Comandi Airesis:

Per avviarlo:

> rails s

Per chiudere Airesis utilizzare la macro `Ctrl+C` nel terminale in esecuzione.

* Comandi SOLR (indicizzatore contenuti):

Per avviarlo: 

> rake sunspot:solr:start

Per fermarlo: 

> rake sunspot:solr:stop

* Comandi Sidekiq

Per avviarlo: 

> sidekiq

Per chiudere Sidekiq utilizzare la macro `Ctrl+C` nel terminale in esecuzione.

### 4. Configurare Airesis
* Nel file `Airesis/config/application.yml` sono inserite tutte le costanti di Airesis.
Potete consultare questa guida dettagliata: [Come configurare "application.xml"](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-%22application.xml%22) per configurarlo al meglio.

* Nel file `Airesis/config/database.yml` è possibile modificare il nome utente e la password dei database di Airesis.

**Attenzione:** le password dei database di Airesis devono coincidere con la password di PostgreSQL. 
La password di default di PostgreSQL è `postgres`.

Per cambiare la password di PostgreSQL si può utilizzare il comando:

> sudo -u postgres psql -c "ALTER USER postgres with password 'postgres';"

* Nel file `Airesis/config/paypal.yml` è possibile aggiungere i dati per le donazioni attraverso il servizio PayPal.

### 5. Strumento pgAdmin
Con pgAdmin è possibile gestire facilmente i database PostgreSQL di Airesis tramite l'interfaccia grafica. 
pgAdmin è già stato installato precedentemente con Airesis.

Dopo averlo aperto utilizzare i seguenti dati per configurare la connessione

* Per la connessione ai database:

 Nome: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _la password che avete inserito in PostgreSQL_

## 6. Suggerimenti
### 6.1 Ottenere permessi di scrittura per Airesis
Per poter ottenere i permessi di scrittura, e poter modificare le cartelle ed i file di Airesis utilizzare il seguente comando

> sudo chmod -R 777 Airesis

### 6.2 Problema di indicizzazione contenuti
Se durante l'utilizzo di Airesis, notate che le vostre proposte, blogs, gruppi, non vengono correttamente indicizzati nelle rispettive categorie procedete in questo modo

1.) Disattivare momentaneamente Sidekiq con `Ctrl+C`

2.) In una nuovo terminale dalla cartella di Airesis lanciare il comando

> rake sunspot:solr:reindex

3.) Riattivate Sidekiq

### 6.3 Problema di apertura del database in PgAdmin
Se non riuscite ad accedere ai database di Airesis tramite PgAdmin vi basta riavviare PostgreSQL con il comando 

> sudo service postgresql restart

### 6.4 Problema di avvio Sidekiq in Redis
Se non riuscite ad avviare Sidekiq poiché il server Redis risulta già avviato, vi basta riavviarlo con il comando 

> sudo service redis-server restart