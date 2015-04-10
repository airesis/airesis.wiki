**Attenzione:** _Questa guida è riferita ad **Airesis v. 4.1.0.1** e superiori_


1.) Creare una cartella "ssl" nella directory di Airesis.

2.) Create la vostra key pubblica ed il vostro certificato Web Server SSL per il vostro dominio. Potete ottenerne uno gratis attraverso [StartSSL](https://www.startssl.com/) 

3.) Nel file _config/environments/production.rb_ modificare `config.force_ssl = false` in `config.force_ssl = true`.
Questa impostazione servirà per forzare il reindirizzamento di tutte le connessioni http su https.

4.) Aprire la prima istanza del terminale e lanciare Airesis sulla porta 80 con il comando `rvmsudo thin start -p 80`

Ciò affinché tutte le connessioni ad http vengano effettivamente reindirizzate su https.

5.) Aprire la seconda istanza del terminale e lanciare Airesis sulla porta 443 con il comando `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Attenzione:** sostituire _/Airesis/ssl/_ con la locazione corretta della vostra key ed il vostro certificato.

**Attenzione:** la porta standard per `http` è `80`, mentre la porta standard per `https` è `443`.

6.) Lanciare SOLR e successivamente Sidekiq utilizzando i comandi tradizionali per la modalità produzione descritti nella guida base all'installazione di Airesis.