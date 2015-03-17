1.) Creare una cartella "ssl" nella directory di Airesis.

2.) Create la vostra key pubblica ed il vostro certificato Web Server SSL per il vostro dominio. Potete ottenerne uno gratis attraverso [StartSSL](https://www.startssl.com/) 

3.) Nel file config/environments/production.rb modificare `config.force_ssl = false` in `config.force_ssl = true`.
Questa impostazione servirà per forzare il reindirizzamento di tutte le connessioni http su https.

4.) Lanciare Airesis attraverso il comando `rvmsudo thin start -p 80 -e production`.

5.) Aprire un secondo terminale e lanciare una seconda instanza di Airesis con il comando `rvmsudo thin start -p 443 --ssl --ssl-key-file ~/Portale/ssl/ssl.key --ssl-cert-file ~/Portale/ssl/ssl.crt -e production`

Attenzione: è necessario aprire tutte e due le instanze, la prima su http (porta 80) la seconda invece su https (porta 443), affinché tutte le connessioni siano effettivamente reindirizzate da http ad https.

6.) In una terza instanza del terminale lanciare SOLR e successivamente Sidekiq utilizzando i comandi tradizionali per la modalità produzione descritti nella guida base all'installazione di Airesis.