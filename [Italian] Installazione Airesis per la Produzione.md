**Attenzione:** Assicuratevi di aver completato la guida [Environment configuration](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Environment-configuration) prima di procedere con l'installazione di Airesis.

_La guida è basata su Airesis v. 4.0.6 e farà riferimento ad Ubuntu 14.04 (una distribuzione Debian Based) e quindi alcuni comandi potrebbero essere diversi o non essere presenti in distribuzioni non derivate da debian._

##1 - Sostituire Ruby

* installare Ruby 2.1.5
`rvm install 2.1.5`

* definire Ruby 2.1.5 la versione di default del sistema
 
 `rvm use 2.1.5 --default`

* al termine dare il comando
`ruby -v`
per verificare la corretta installazione.

##2 - Scaricare Yachtsman/Airesis/docker

Scaricare Yachtsman/Airesis/docker che trovate al seguente indirizzo:

* `[https://github.com/Yachtsman/Airesis/tree/docker](https://github.com/Yachtsman/Airesis/tree/docker)`

##3 - Configurare l’applicazione




sudo nano /etc/default/docker


sudo fig -p airesis build