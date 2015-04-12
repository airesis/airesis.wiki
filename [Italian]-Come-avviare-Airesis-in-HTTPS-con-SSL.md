**Attenzione:** _Questa guida è riferita ad **Airesis v. 4.1.0.1** e superiori_


1.) Creare una cartella "ssl" nella directory di Airesis.

2.) Create la vostra key pubblica ed il vostro certificato Web Server SSL per il vostro dominio. Potete ottenerne uno gratis attraverso [StartSSL](https://www.startssl.com/) 

3.) Aprire il terminale e lanciare Airesis sulla porta 443 con il comando `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Attenzione:** sostituire _/Airesis/ssl/_ con la locazione corretta della vostra key ed il vostro certificato.

**Attenzione:** la porta standard per `https` è `443`.

4.) A questo punto bisogna impostare l'URL redirect del vostro sito da `http` in `https`, ciò è possibile farlo attraverso i DNS del vostro dominio. Oppure è possibile utilizzare il servizio [Cloudflare](https://www.cloudflare.com/) per poter utilizzare l'URL Forwarding.

5.) Infine lanciare SOLR e successivamente Sidekiq utilizzando i comandi tradizionali per la modalità produzione descritti nella guida base all'installazione di Airesis.