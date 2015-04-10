**Warning:** _Questa guide is related to Airesis **v. 4.1.0.1** and higher_

1.) Create a folder "ssl" in the directory of Airesis.

2.) Create your public key and your Web Server SSL certificate for your domain. You can get one free through [StartSSL](https://www.startssl.com/).

3.) In the file _config/environments/production.rb_ change `config.force_ssl = false` to `config.force_ssl = true`.
This setting will be used to force the redirection of all connections http to https.

4.) Open the first terminal instance and start Airesis on port 80 with the command `rvmsudo thin start -p 80`

This will ensure that all connections are actually redirected to http to https.

5.) Open the second terminal instance and start Airesis on port 443 with the command `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Warning:** replace _/Airesis/ssl/_ with the correct location of your key and your certificate.

**Warning:** the standard port for `http` is `80`, while the standard port for `https` is `443`.

6.) Start SOLR and then start Sidekiq using traditional commands for production described in the base guide of Airesis installation.