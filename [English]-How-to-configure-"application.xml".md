### 1 - Configure social applications
##### 1.1 [Optional] Configure the Facebook application

> FACEBOOK_APP_ID: "_insert id here_"

> FACEBOOK_APP_SECRET: "_insert secret here_"

If you do not know how to do, please consult [this](https://developers.facebook.com/docs/web/tutorials/scrumptious/register-facebook-application?locale=it_IT) guide.

##### 1.2 [Optional] Configure the Twitter application

> TWITTER_APP_ID: "_insert id here_"

> TWITTER_APP_SECRET: "_insert secret here_"

The procedure is the same one used to create the Facebook application. You can create a Twitter application from [this](https://spring.io/guides/gs/register-twitter-app/) page.

##### 1.3 [Optional] Configure the Google application

> GOOGLE_APP_ID: "_insert id here_"

> GOOGLE_APP_SECRET: "_insert secret here_"

The procedure is the same used for the creation of the application for the other social. You can create a Google application from [this](https://console.developers.google.com/project) page.

##### 1.4 Configure Google Maps

> MAPS_API_KEY: "_insert here your key to use the service of google maps in Airesis_"

You can create your Google Maps Key from [this](https://developers.google.com/maps/web/) page.

##### 1.5 Configure Google Recaptcha

> RECAPTCHA_PUBLIC: "_insert here the recaptcha public key_"

> RECAPTCHA_PRIVATE: "_insert here the recaptcha private key_"

You can generate the Google Recaptcha keys from [this](https://www.google.com/recaptcha/intro/index.html) page.

##### 1.6 [Configure the Geocoding service](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Configure-the-Geocoding-service)

### 2 - [Configure the email server](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-the-email-server-using-Gmail)

### 3 - Configure newsletter parameters
These parameters are used to manage information about events and news of the platform. You can omit the social networks that will not be used.

> NEWSLETTER_FROM_ADDRESS: "email address" 

The newsletter is sent on behalf of this email.

> NEWSLETTER_TWITTER_URL: "twitter url account"

> NEWSLETTER_FACEBOOK_URL: "facebook url account"

> NEWSLETTER_GOOGLEPLUS_URL: "googleplus url account"

> NEWSLETTER_PREFERENCES_URL: "http://your- domain/users/alarm_preferences" 

The address of the user management.

> NEWSLETTER_HOME_URL: "your- domain"

### 4 - Configure the email account for feedbacks (Send Feedbacks)
Set these values ​​to send and receive feedback from the users

> FEEDBACK_SENDER: "Feedback <email for sending feedback to users>"

> FEEDBACK_RECEIVER: "email on which receive reports from users"

### 5 - Configure the email account used by services
The email address used by all email services

> DEFAULT_FROM: "App <the sender email>"

> NOREPLY_EMAIL: "No Reply <the recipient of the email>"

When Airesis crashes, or the background processes of Airesis send a message, they will be received through the email quoted above.

### 6 - Configure the administrator account

> APP_SHORT_NAME: "_Airesis_"

> APP_LONG_NAME: "_Airesis - Choose to participate_"

> APP_EMAIL_ADDRESS: "_enter here the main email of Airesis_"

(appear in some parts of the site including the Conditions)

> SITE: "_enter here the address of your website_"

> ADMIN_EMAIL: "_enter here the email of your administrator account_"

> ADMIN_PASSWORD: "_insert here the password for your administrator account_"

### 7 - Configure DEVISE SECRET KEY
Place the terminal in the root of Airesis and run the following command

> rake secret

Add the secret key generated in the parameter `DEVISE_SECRET_KEY: "here"`

### 8 - [Configure Amazon Simple Storage (S3)](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-Amazon-Simple-Storage-(S3))

### 9 - Configure Constants
> ACTIVE_USERS_PERCENTAGE: "100"

This variable represents the percentage of active users of the entire platform necessary to calculate the quorum for Open Space ONLY. This variable is useful to provide quorum accessible open space.

The calculation is **quorum.percentage * (users * ACTIVE_USER_PERCENTAGE)**

First example: if you have 100 registered users and a 50% quorum the number of valutations and votes is 50 **(0.5 * (100 * 1))**.

Second example: if you change this value to 30, then the number of valutations and votes will be 15 **(0.5 * (100 * 0.3))**.

Third example: if you change this value to 10, then the number of valutations and votes will be 5 **(0.5 * (100 * 0.1))**.

> CONTRIBUTE_MAX_LENGTH: "2200"

This variable represents the maximum length for a contribute or a comment in proposals or blog.

> CONTRIBUTE_MARKS: "3"

This variable represents the minimum amount of marks for a contribute to be eligible for deletion.

> DEBATE_VOTE_DIFFERENCE: "10"

This variable represents the minimum amount of time between the end of debate and the beginning of vote. please do not set it below ten (10) minutes.

> COMMENTS_PER_PAGE: "5"

This variable represents the max number of comments per page.

> PROPOSALS_PER_PAGE: "10"

This variable represents the max number of proposals per page.

> TOPICS_PER_PAGE: "10"

This variable represents the max number of topics per page.

> LIMIT_COMMENTS: "false"

This variable when activated allows you to place a time limit on the contributions and comments for each user. 
To activate change " false " to " true".

> COMMENTS_TIME_LIMIT: "30"

If contributes and comments are limited (through the above variable) this is the minimum amount of time between two subsequent comments from the same user. Must be specified in seconds.

> LIMIT_PROPOSALS: "false"

This variable when activated allows you to place a time limit on the proposals for each user .
To activate change " false " to " true".

> PROPOSALS_TIME_LIMIT: "60"

If proposals are limited (through the above variable) this is the minimum amount of time between two subsequent proposals from the same user. Must be specified in seconds.

> LIMIT_GROUPS: "true"

This variable when activated allows to insert a time limit to the creation of groups by a user.
To activate change " false " to " true".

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