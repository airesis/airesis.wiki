**Warning:** _Questa guide is related to Airesis **v. 4.1.0.1** and higher_

1.) Create a folder "ssl" in the directory of Airesis.

2.) Create your public key and your Web Server SSL certificate for your domain. You can get one free through [StartSSL](https://www.startssl.com/).

3.) Open terminal and start Airesis on port 443 with the command `rvmsudo thin start -p 443 --ssl --ssl-disable-verify --ssl-key-file ~/Airesis/ssl/ssl.key --ssl-cert-file ~/Airesis/ssl/ssl.crt -e production`

**Warning:** replace _/Airesis/ssl/_ with the correct location of your key and your certificate.

**Warning:** the standard port for `https` is `443`.

* Start SOLR and then start Sidekiq using traditional commands for production described in the base guide of Airesis installation.

* At this point you have to set the URL redirect of your site from `http` to `https`, this can be done through the DNS of your domain. Or you can use the service [Cloudflare](https://www.cloudflare.com/) to use the URL Forwarding.

* Finally start the sub-processes of Airesis using the same mode commands used in development mode.

