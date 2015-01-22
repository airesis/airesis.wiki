### 1 - Configurare le applicazioni social
#####1.1 [Facoltativo] Configurare l'applicazione Facebook

> FACEBOOK_APP_ID: "_inserisci qui l'id_"

> FACEBOOK_APP_SECRET: "_inserisci qui il secret_"

Se non sapete come fare, vi consigliamo di consultare [questa](http://www.robertoiacono.it/facebook-wordpress-plugin/) guida.

#####1.2 [Facoltativo] Configurare l'applicazione Twitter

> TWITTER_APP_ID: "_inserisci qui l'id_"

> TWITTER_APP_SECRET: "_inserisci qui il secret_"

Il procedimento è lo stesso utilizzato per la creazione dell'applicazione per Facebook. Potete creare un'applicazione twitter da [questa](https://dev.twitter.com/) pagina.

#####1.3 [Facoltativo] Configurare l'applicazione Google

> GOOGLE_APP_ID: "_inserisci qui l'id_"

> GOOGLE_APP_SECRET: "_inserisci qui il secret_"

Il procedimento è lo stesso utilizzato per la creazione dell'applicazione per gli altri social. Potete creare un'applicazione google da [questa](https://developers.google.com/google-apps/) pagina.

#####1.4 Configurare Google Maps

> MAPS_API_KEY: "_inserire qui la vostra chiave per utilizzare il servizio maps di google in Airesis_"

Potete generare la vostra Google Maps Key da [questa](https://developers.google.com/maps/web/) pagina.

#####1.5 Configurare il Google Recaptcha

> RECAPTCHA_PUBLIC: "_inserire qui la chiave pubblica del recaptcha_"

> RECAPTCHA_PRIVATE: "_inserire qui la chiave privata del recaptcha_"

Potete generare le chiavi Google Recaptcha da [questa](https://www.google.com/recaptcha/intro/index.html) pagina.

#####1.6 Configurare il servizio di Geocoding

> GEOSPATIAL_NAME: "_inserisci qui l'username_"

Viene usato per geocodificare gli utenti quando si registrano. Il servizio usato è [http://www.geonames.org/](http://www.geonames.org/). È usato da [https://github.com/panthomakos/timezone](https://github.com/panthomakos/timezone) per ottenere il timezone degli utenti basandosi sulla latitudine e la longitudine.

### 2 - [Configurare il server email](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-il-server-email-usando-Gmail)

### 3 - Configurare i parametri newsletter
Questi parametri permettono di gestire informazioni su eventi e novità della piattaforma. È possibile omettere i social networks che non si intende utilizzare.

> NEWSLETTER_FROM_ADDRESS: "l'indirizzo email"

La newsletter viene inviata a nome di questa email.

> NEWSLETTER_TWITTER_URL: "url dell'account twitter"

> NEWSLETTER_FACEBOOK_URL: "url dell'account facebook"

> NEWSLETTER_GOOGLEPLUS_URL: "url dell'account googleplus"

> NEWSLETTER_PREFERENCES_URL: "http://il-vostro-dominio/users/alarm_preferences"

L'indirizzo della gestione degli utenti.

> NEWSLETTER_HOME_URL: "il-vostro-dominio"

### 4 - [Facoltativo] Configurare l'account email degli errori
Quando Airesis va incontro ad un errore, apparirà un avviso e verrà automaticamente inviata un email. 
I seguenti campi riguardano rispettivamente il mittente ed il destinatario per la recezione degli errori di Airesis.

> ERROR_SENDER: "inserire qui l'email del mittente"

> ERROR_RECEIVER: "inserire qui l'email del destinatario"

Per l'email del destinatario, è possibile aggiungere anche più di una email separandole da una virgola.

### 5 - Configurare i dati per l'accesso in amministratore

> APP_SHORT_NAME: "_Airesis_"

> APP_LONG_NAME: "_Airesis - Scegli di partecipare_"

> APP_EMAIL_ADDRESS: "_inserite qui l'email principale di Airesis_"

(comparirà in alcune parti del sito tra cui le Condizioni)

> SITE: "_inserite qui l'indirizzo del vostro sito web_"

> ADMIN_EMAIL: "_inserite qui l'email del vostro account amministratore_"

> ADMIN_PASSWORD: "_inserire qui la password del vostro account amministratore_"

### 6 - Configurare DEVISE SECRET KEY
Posizionare il terminale nella root di Airesis e lanciare il seguente comando

> rake secret

Aggiungere la secret key generata nel parametro `DEVISE_SECRET_KEY: "qui"` 

### 7 - [Configurare Amazon Simple Storage (S3)](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-Amazon-Simple-Storage-(S3))