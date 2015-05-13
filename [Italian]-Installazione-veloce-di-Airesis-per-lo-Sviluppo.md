Installare Airesis non è mai stato più facile. Nella fase di sviluppo è possibile apportare modifiche (grafiche o altro...) alla propria folk prima dell'utilizzo nella modalità produzione, oppure, supportare il team nello sviluppo del software.
 
_Questa guida è testata su **Ubuntu Desktop 14.04 64-bit** e **Ubuntu Desktop 15.04 64-bit** basata su **Airesis v. 4.2.0** e farà riferimento ad **Ubuntu Desktop 15.04 64-bit**._

### 1. Installazione
* Scaricare lo script di installazione da [questo](http://www.enterprisedb.com/products-services-training/pgdownload) indirizzo.

* Concedere i permessi di esecuzione con il comando `chmod +x setup-dev_airesis4-IT.sh`

* Avviare lo script con il comando `sudo ./setup-dev_airesis4-IT.sh`.

* Pazientare l'installazione durerà circa 30 minuti ed installarà tutti i requisiti necessari.

* Una volta che l'installazione sarà terminata l’applicazione sarà avviata e raggiungibile all'indirizzo [http://localhost:3000/?l=it-IT](http://localhost:3000/?l=it-IT). 

* L'ultimo passo è avviare i processi SOLR e Sidekiq attraverso una nuova istanza del terminale posizionato nella locazione di Airesis. Di seguito i comandi

### 2. Richiamare RVM
Ogni volta che si utilizza una nuova istanza del terminale per avviare Airesis o i suoi processi eseguire prima i due seguenti comandi


* Comandi Airesis:
Per avviarlo

> rails s

Per chiudere Airesis utilizzare la macro `Ctrl+C` nel terminale in esecuzione.

* Comandi SOLR (indicizzatore contenuti):
Per avviarlo: 

> rake sunspot:solr:start

Per fermarlo: 

> rake sunspot:solr:stop
  
Attenzione: SOLR necessita di Java per avviarsi, se non è installato è possibile farlo con il comando `sudo apt-get install openjdk-8-jdk`

* Avviare Sidekiq con il comando 

> sidekiq

Per chiudere Sidekiq basta premere contemporaneamente `Ctrl+C` nel terminale.


### 1.5 Configurazione pgAdmin
Con pgAdmin è possibile gestire facilmente i database PostgreSQL di Airesis tramite l'interfaccia grafica.

* Per la connessione ai database:

 Nome: _Airesis_

 Host: _localhost_

 Username: _postgres_

 Password: _la password che avete inserito in PostgreSQL_

### 1.6 Installare Redis IO
* E' indispensabile installare anche Redis IO. Il comando è il seguente:

> sudo apt-get install redis-server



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

-----------





-------------------------------------------------------------------------------------
## 3. Suggerimenti
### 3.1 Problema di indicizzazione contenuti
Se durante l'utilizzo di Airesis, notate che le vostre proposte, blogs, gruppi, non vengono correttamente indicizzati nelle rispettive categorie procedete in questo modo

1.) Disattivare momentaneamente Sidekiq con `Ctrl+C`

2.) In una nuovo terminale dalla cartella di Airesis lanciare il comando `rake sunspot:solr:reindex`

3.) Riattivate Sidekiq

### 3.2 Problema di apertura del database in PgAdmin
Se non riuscite ad accedere ai database di Airesis tramite PgAdmin vi basta riavviare PostgreSQL con il comando `sudo service postgresql restart` 

### 3.3 Problema di avvio Sidekiq in Redis
Se non riuscite ad avviare Sidekiq poiché il server Redis risulta già avviato, vi basta riavviarlo con il comando `sudo service redis-server restart`