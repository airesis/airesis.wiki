### 1 - Set the SSL

> FORCE_SSL: "_true or false_"

This option allow to force use of SSL protocol (https) on your Airesis application.

You can set `true` if you want force SSL, or you can set `false` if you don't want it.

### 2 - [Optional] Set the Secret Key
> SECRET_KEY_BASE: "_insert your secret key here_"

### 3 - Configure social applications
##### 3.1 [Optional] Configure the Facebook application

> FACEBOOK_APP_ID: "_insert id here_"

> FACEBOOK_APP_SECRET: "_insert secret here_"

If you do not know how to do, please consult [this](https://developers.facebook.com/docs/web/tutorials/scrumptious/register-facebook-application?locale=it_IT) guide.

##### 3.2 [Optional] Configure the Twitter application

> TWITTER_APP_ID: "_insert id here_"

> TWITTER_APP_SECRET: "_insert secret here_"

The procedure is the same one used to create the Facebook application. You can create a Twitter application from [this](https://spring.io/guides/gs/register-twitter-app/) page.

##### 3.3 [Optional] Configure the Google application

> GOOGLE_APP_ID: "_insert id here_"

> GOOGLE_APP_SECRET: "_insert secret here_"

To create a Google application, go to [this](https://console.developers.google.com/project) page and create a new project. Next go to the `APIs & auth` menu, then go to `Credentials` submenu. Click on `Create new Client ID` and then select `Web application`, fill in all necessary fields. In the next window select `Web application` and insert `JavaScript origins` and `redirect URIs` of your domain respecting the example. Use `Client ID` for `GOOGLE_APP_ID` ​​and `Client secret` for `GOOGLE_APP_SECRET`.

##### 3.4 [Optional] Configure the Meetup application

> MEETUP_APP_ID: "_insert id here_"

> MEETUP_APP_SECRET: "_insert secret here_"

You can create a Meetup application from [this](http://www.meetup.com/meetup_api/auth/#keys) page.

##### 3.5 [Optional] Configure the Linkedin application

> LINKEDIN_APP_ID: "_insert id here_"

> LINKEDIN_APP_SECRET: "_insert secret here_"

You can create a Linkedin application from [this](https://developer.linkedin.com/docs/oauth2) page.

##### 3.6 Configure Google Maps

> MAPS_API_KEY: "_insert here your key to use the service of google maps in Airesis_"

To create a Google Maps Key, go to [this](https://console.developers.google.com/project) page and create a new project. Next go to the `APIs & auth` menu, then go to `Credentials` submenu. Click on `Create new Key` and then select `Browser key` and enter your domain. Use `API key` for `MAPS_API_KEY`.

##### 3.7 [Optional] Configure Google Analytics

> GOOGLE_ANALYTICS_ID: "_your google analytics id_"

You can create a Google Analytics account (with id) from [this](http://www.google.com/analytics/) page.

##### 3.8 Configure Google Recaptcha

> RECAPTCHA_PUBLIC: "_insert here the recaptcha public key_"

> RECAPTCHA_PRIVATE: "_insert here the recaptcha private key_"

You can generate the Google Recaptcha keys from [this](https://www.google.com/recaptcha/intro/index.html) page.

##### 3.9 [Configure the Geospatial service](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-Configure-the-Geocoding-service)

### 4 - [Configure the email server](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-the-email-server-using-Gmail)

### 5 - Configure newsletter parameters
These parameters are used to manage information about events and news of the platform. You can omit the social networks that will not be used.

> NEWSLETTER_FROM_ADDRESS: "_email address_" 

The newsletter is sent on behalf of this email.

> NEWSLETTER_TWITTER_URL: "_twitter url account_"

> NEWSLETTER_FACEBOOK_URL: "_facebook url account_"

> NEWSLETTER_GOOGLEPLUS_URL: "_googleplus url account_"

> NEWSLETTER_PREFERENCES_URL: "_http://your-domain_/users/alarm_preferences" 

The address of the user management.

> NEWSLETTER_HOME_URL: "_your domain_"

### 6 - Configure the email account for feedbacks (Send Feedbacks)
Set these values ​​to send and receive feedback from the users

> FEEDBACK_SENDER: "Feedback <email for sending feedback to users>"

> FEEDBACK_RECEIVER: "email on which receive reports from users"

### 7 - Configure the email account used by services
The email address used by all email services

> DEFAULT_FROM: "App <the sender email>"

> NOREPLY_EMAIL: "No Reply <the recipient of the email>"

When Airesis crashes, or the background processes of Airesis send a message, they will be received through the email quoted above.

### 8 - Configure the administrator account

> APP_SHORT_NAME: "_Airesis_"

> APP_LONG_NAME: "_Airesis - Choose to participate_"

> APP_EMAIL_ADDRESS: "_enter here the main email of Airesis_"

(appear in some parts of the site including the Conditions)

> SITE: "_enter here the address of your website_"

> ADMIN_EMAIL: "_enter here the email of your administrator account_"

> ADMIN_PASSWORD: "_insert here the password for your administrator account_"

### 9 - Configure Devise
Place the terminal in the root of Airesis and run the following command

> rake secret

Add the secret key generated in the parameter `DEVISE_SECRET_KEY: "here"`

### 10 - [Configure Amazon Simple Storage (S3)](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-Amazon-Simple-Storage-(S3))

### 11 - [Configure Amazon Cloudfront for assets and resources](https://github.com/coorasse/Airesis/wiki/%5BEnglish%5D-How-to-configure-Amazon-CloudFront)

### 12 - [Optional] Configure Constants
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

If groups creation is limited (through the above variable) this is the minimum amount of time between two subsequent creations from the same user. Must be specified in hours.

> ROTP_DRIFT: "20"

If you are using tokens for voting yoy may need to set a drift for token creation.

> DEFAULT_CHANGE_ADVANCED_OPTIONS: "false"

This variable when activated allows users to group the ability to modify the settings of a proposal when it is created. To activate change " false " to " true".

Default is false: it means that the proposals settings will be selected by the group administrator

> DEFAULT_ANONIMA: "true"

This variable when activated gives users the chance to face the phase of debate anonymously.

Default is true: it means that the proposal's discussion will be anonimous

To activate change " false " to " true".

> DEFAULT_GROUP_ACTIONS: "1, 2, 6, 7, 8, 9, 11, 12"

This variable indicates the default actions activated for users when they join a group. Look at GroupAction model to see available values.

Warning this is an expert variable, don't touch it if you don't know what are you going to do.

> DEFAULT_AREA_ACTIONS: "6, 7, 8, 11, 12"

This variable indicates the default actions activated for users when they join in a group area. Look at GroupAction model to see available values

Warning this is an expert variable, don't touch it if you don't know what are you going to do.

> OTHERS_CHOOSE_VOTE_DATE_DAYS: "5"

This variable indicates the number of days after which if the author has not chose a voting date, the users which have the right to choose a vote day, can do it.

### 13 - [Optional] Configure Paypal

> PAYPAL_MERCHANT: ""

> PAYPAL_URL: "https://www.sandbox.paypal.com/cgi-bin/webscr"

Replace the Paypal variables as you like, or delete them from config/application.yml if you do not intend to use.