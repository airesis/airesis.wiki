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

The procedure is the same used for the creation of the application for the other social. You can create a Google application from [this](https://developers.google.com/google-apps/) page.

##### 1.4 Configure Google Maps

> MAPS_API_KEY: "_insert here your key to use the service of google maps in Airesis_"

You can create your Google Maps Key from [this](https://developers.google.com/maps/web/) page.

##### 1.5 Configure Google Recaptcha

> RECAPTCHA_PUBLIC: "_insert here the recaptcha public key_"

> RECAPTCHA_PRIVATE: "_insert here the recaptcha private key_"

You can generate the Google Recaptcha keys from [this](https://www.google.com/recaptcha/intro/index.html) page.

##### 1.6 Configure the Geocoding service

> GEOSPATIAL_NAME: "_insert here the username_"

Is used to geocode users when they first sign to Airesis. The service that is used is [http://www.geonames.org/](http://www.geonames.org/). It is used by [https://github.com/panthomakos/timezone](https://github.com/panthomakos/timezone) to get the timezone of the users based on the latitude and longitude.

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

### 4 - [Optional] Configure the email account of the errors
When Airesis detects an error, a warning and will be automatically sent an email. The following fields concern respectively the sender and the receiver for the errors reception of Airesis.

> ERROR_SENDER: "enter here the email sender"

> ERROR_RECEIVER: "insert here the recipient's email"

For the recipient's email, you can also add more than one email separated by a comma.

### 5 - Configure the administrator account

> APP_SHORT_NAME: "_Airesis_"

> APP_LONG_NAME: "_Airesis - Choose to participate_"

> APP_EMAIL_ADDRESS: "_enter here the main email of Airesis_"

(appear in some parts of the site including the Conditions)

> SITE: "_enter here the address of your website_"

> ADMIN_EMAIL: "_enter here the email of your administrator account_"

> ADMIN_PASSWORD: "_insert here the password for your administrator account_"

### 6 - Configure DEVISE SECRET KEY
Place the terminal in the root of Airesis and run the following command

> rake secret

Add the secret key generated in the parameter `DEVISE_SECRET_KEY: "here"`

### 7 - [Configure Amazon Simple Storage (S3)](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-Amazon-Simple-Storage-(S3))