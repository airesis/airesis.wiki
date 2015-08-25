### 1 - Imposta l'SSL

> FORCE_SSL: "_true or false_"

Questa opzione permette di forzare l'uso del protocollo SSL (https) sulla tua applicazione Airesis.

È possibile impostare `true` se si intende forzare l'utilizzo dell'SSL, oppure si può impostare `false` se non si intende usarlo.

### 2 - [Facoltativo] Imposta la Secret Key
> SECRET_KEY_BASE: "_inserisci la tua secret key qui_"

### 3 - Configurare le applicazioni social
##### 3.1 [Facoltativo] Configurare l'applicazione Facebook

> FACEBOOK_APP_ID: "_inserisci qui l'id_"

> FACEBOOK_APP_SECRET: "_inserisci qui il secret_"

Se non sapete come fare, vi consigliamo di consultare [questa](http://www.robertoiacono.it/facebook-wordpress-plugin/) guida.

##### 3.2 [Facoltativo] Configurare l'applicazione Twitter

> TWITTER_APP_ID: "_inserisci qui l'id_"

> TWITTER_APP_SECRET: "_inserisci qui il secret_"

Il procedimento è lo stesso utilizzato per la creazione dell'applicazione per Facebook. Potete creare un'applicazione twitter da [questa](https://dev.twitter.com/) pagina.

##### 3.3 [Facoltativo] Configurare l'applicazione Google

> GOOGLE_APP_ID: "_inserisci qui l'id_"

> GOOGLE_APP_SECRET: "_inserisci qui il secret_"

Per creare un'applicazione Google, recarsi in [questa](https://console.developers.google.com/project) pagina e creare un nuovo progetto. Successivamente recarsi nel menù `APIs & auth`, quindi nel sottomenù `Credentials`. Cliccare su `Create new Client ID` e nella finestra che si apre selezionare `Web application`, compilare tutti i campi necessari. Nella finestra successiva selezionate `Web application` ed inserire il `JavaScript origins` e il `redirect URIs` del vostro dominio rispettando l'esempio. Utilizzare il `Client ID` per il `GOOGLE_APP_ID` ed il `Client Secret` per il campo `GOOGLE_APP_SECRET`.

##### 3.4 [Facoltativo] Configurare l'applicazione Meetup

> MEETUP_APP_ID: "_inserisci qui l'id_"

> MEETUP_APP_SECRET: "_inserisci qui il secret_"

È possibile creare un'applicazione Meetup da [questa](http://www.meetup.com/meetup_api/auth/#keys) pagina.

##### 3.5 [Facoltativo] Configurare l'applicazione Linkedin

> LINKEDIN_APP_ID: "_inserisci qui l'id_"

> LINKEDIN_APP_SECRET: "_inserisci qui il secret_"

È possibile creare un'applicazione Meetup da Linkedin [questa](https://developer.linkedin.com/docs/oauth2) pagina.

##### 3.6 Configurare Google Maps

> MAPS_API_KEY: "_inserire qui la vostra chiave per utilizzare il servizio maps di google in Airesis_"

Per generare la vostra MAPS_API_KEY, recarsi in [questa](https://console.developers.google.com/project) pagina e successivamente recarsi nel menù `APIs & auth`, quindi nel sottomenù `Credentials`. Cliccare su `Create new Key` e nella finestra che si apre selezionare `Browser key` ed inserire il vostro dominio. Utilizzare `API key` per il campo `MAPS_API_KEY`.

##### 3.7 [Facoltativo] Configurare Google Analytics

> GOOGLE_ANALYTICS_ID: "_il tuo google analytics id_"

Puoi creare un account Google Analytics (con id) da [questa](http://www.google.com/analytics/) pagina.

#####3.8 Configurare il Google Recaptcha

> RECAPTCHA_PUBLIC: "_inserire qui la chiave pubblica del recaptcha_"

> RECAPTCHA_PRIVATE: "_inserire qui la chiave privata del recaptcha_"

Potete generare le chiavi Google Recaptcha da [questa](https://www.google.com/recaptcha/intro/index.html) pagina.

##### 3.9 [Configurare il servizio Geospatial](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Configurare-il-servizio-di-Geocoding)

### 4 - [Configurare il server email](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-il-server-email-usando-Gmail)

### 5 - Configurare i parametri newsletter
Questi parametri permettono di gestire informazioni su eventi e novità della piattaforma. È possibile omettere i social networks che non si intende utilizzare.

> NEWSLETTER_FROM_ADDRESS: "_l'indirizzo email_"

La newsletter viene inviata a nome di questa email.

> NEWSLETTER_TWITTER_URL: "_url dell'account twitter_"

> NEWSLETTER_FACEBOOK_URL: "_url dell'account facebook_"

> NEWSLETTER_GOOGLEPLUS_URL: "_url dell'account googleplus_"

> NEWSLETTER_PREFERENCES_URL: "_http://il-vostro-dominio/users/alarm_preferences_"

L'indirizzo della gestione degli utenti.

> NEWSLETTER_HOME_URL: "_il-vostro-dominio_"

### 6 - Configurare l'account email dei feedbacks (Invio segnalazioni)
Impostare questi valori per inviare e ricevere feedback da parte degli utenti

> FEEDBACK_SENDER: "Feedback <email di invio feedback agli utenti>"

> FEEDBACK_RECEIVER: "email su cui ricevere le segnalazioni da parte degli utenti"

### 7 - Configurare l'account email utilizzato dai servizi
L'indirizzo email su cui si basano tutti i servizi di posta elettronica

> DEFAULT_FROM: "App <il mittente email>"

> NOREPLY_EMAIL: "No Reply <il destinatario delle email>"

Quando Airesis va incontro ad un errore, oppure i processi in background di Airesis inviano una segnalazione, saranno ricevute attraverso l'email sopra citata.

### 8 - Configurare i dati per l'accesso in amministratore

> APP_SHORT_NAME: "_Airesis_"

> APP_LONG_NAME: "_Airesis - Scegli di partecipare_"

> APP_EMAIL_ADDRESS: "_inserite qui l'email principale di Airesis_"

(comparirà in alcune parti del sito tra cui le Condizioni)

> SITE: "_inserite qui l'indirizzo del vostro sito web_"

> ADMIN_EMAIL: "_inserite qui l'email del vostro account amministratore_"

> ADMIN_PASSWORD: "_inserire qui la password del vostro account amministratore_"

### 9 - Configurare Devide
Posizionare il terminale nella root di Airesis e lanciare il seguente comando

> rake secret

Aggiungere la secret key generata nel parametro `DEVISE_SECRET_KEY: "qui"` 

### 10 - [Configurare Amazon Simple Storage (S3)](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-Amazon-Simple-Storage-(S3))

### 11 - [Configurare Amazon CloudFront](https://github.com/coorasse/Airesis/wiki/%5BItalian%5D-Come-configurare-Amazon-CloudFront)

### 12 - [Facoltativo] Configurare le Costanti
> ACTIVE_USERS_PERCENTAGE: "100"

Questa variabile rappresenta la percentuale di utenti attivi dell'intera piattaforma necessaria per calcolare i quorum SOLO nello Spazio Comune. Questa variabile è utile per fornire quorum accessibili nello spazio aperto.

Il calcolo è **quorum.percentage * (users * ACTIVE_USER_PERCENTAGE)**

Primo esempio se si dispone di 100 utenti registrati e un quorum del 50%, il numero di valutazioni e voti necessari sarà 50 **(0.5 * (100 * 1))**.

Secondo esempio se si modifica ACTIVE_USERS_PERCENTAGE: "30", allora il numero di valutazioni e voti necessari saranno 15 **(0.5 * (100 * 0.3))**.

Terzo esempio se si modifica ACTIVE_USERS_PERCENTAGE: "10", allora il numero di valutazioni e voti necessari saranno 5 **(0.5 * (100 * 0.1))**.

> CONTRIBUTE_MAX_LENGTH: "2200"

Questa variabile rappresenta la lunghezza massima di un contributo o un commento nelle proposte o nei blog.

> CONTRIBUTE_MARKS: "3"

Questa variabile rappresenta l'importo minimo di marchi per un contributo per essere ammissibili per l'eliminazione.

> DEBATE_VOTE_DIFFERENCE: "10"

Questa variabile rappresenta la quantità minima di tempo tra la fine della discussione e l'inizio della votazione. Si prega di non impostarla al di sotto di 10 minuti.

> COMMENTS_PER_PAGE: "5"

Questa variabile rappresenta il numero massimo di commenti per pagina.

> PROPOSALS_PER_PAGE: "10"

Questa variabile rappresenta il numero massimo di proposte per pagina.

> TOPICS_PER_PAGE: "10"

Questa variabile rappresenta il numero massimo di argomenti per pagina.

> LIMIT_COMMENTS: "false"

Questa variabile se attivata permette di inserire un limite temporale dei contribuiti e commenti per ogni utente. Per attivare cambiare "false" in "true" o viceversa per disattivare.

> COMMENTS_TIME_LIMIT: "30"

Se contribuiti e commenti sono limitati (attraverso la variabile precedente) questa è la quantità minima di tempo tra due commenti inseriti dello stesso utente. Deve essere specificato in secondi.

> LIMIT_PROPOSALS: "false"

Questa variabile se attivata permette di inserire un limite temporale delle proposte per ogni utente.
Per attivare cambiare "false" in "true" o viceversa per disattivare.

> PROPOSALS_TIME_LIMIT: "60"

Se le proposte sono limitate (attraverso la variabile precedente) questa è la quantità minima di tempo tra due proposte dello stesso utente. Deve essere specificato in secondi.

> LIMIT_GROUPS: "true"

Questa variabile se attivata permette di inserire un limite temporale alla creazione di gruppi da parte di un utente. Per attivare cambiare "false" in "true" o viceversa per disattivare.

> GROUPS_TIME_LIMIT: "24"

Se la creazioni di gruppi è limitata (attraverso la variabile precedente) questa è la quantità minima di tempo tra due creazioni dello stesso utente. Deve essere specificato in ore.

> ROTP_DRIFT: "20"

Se si utilizza il token per il voto su base annua potrebbe essere necessario impostare un drift per la creazione di token. Deve essere specificato in secondi.

> DEFAULT_CHANGE_ADVANCED_OPTIONS: "false"

Questa variabile se attivata concede agli utenti di un gruppo la possibilità di modificare le impostazioni di una proposta quando questa viene creata. Per attivare cambiare "false" in "true" o viceversa per disattivare.

È impostata di predefinito su falso: ciò significa che le impostazioni delle proposte saranno selezionate dall'amministratore del gruppo.

> DEFAULT_ANONIMA: "true"

Questa variabile se attivata concede agli utenti la possibilità di affrontare la fase di dibattito anonimamente.

È impostata di predefinito su vero: vuol dire che la discussione della proposta sarà anonima.

Per attivare cambiare "false" in "true" o viceversa per disattivare.

> DEFAULT_GROUP_ACTIONS: "1, 2, 6, 7, 8, 9, 11, 12"

Questa variabile indica le azioni predefinite attivate per gli utenti quando si uniscono un gruppo. Guardate il modello GroupAction per conoscere i valori disponibili.

Attenzione queste sono variabili per un esperto, non modificare se non si sa che cosa si ha intenzione di fare.

> DEFAULT_AREA_ACTIONS: "6, 7, 8, 11, 12"

Questa variabile indica le azioni predefinite attivate per gli utenti quando si uniscono in un area di gruppo. Guardate il modello GroupAction per conoscere i valori disponibili.

Attenzione queste sono variabili per un esperto, non modificare se non si sa che cosa si ha intenzione di fare.

> OTHERS_CHOOSE_VOTE_DATE_DAYS: "5"

Questa variabile indica il numero di giorni dopo il quale se l'autore non ha scelto una data di votazione, gli utenti che hanno il diritto di scegliere un giorno per la votazione, possono farlo.

### 13 - [Facoltativo] Configurare Paypal

> PAYPAL_MERCHANT: ""

> PAYPAL_URL: "https://www.sandbox.paypal.com/cgi-bin/webscr"

È possibile sostituire le variabili del servizio Paypal come si preferisce, oppure cancellarle se non si intende usarlo.