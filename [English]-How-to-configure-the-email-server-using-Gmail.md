* In order to use Gmail as an email server, you must have an email from gmail necessary for the purpose. If you do not already have this , you can create one at this address: [https://accounts.google.com/SignUp](https://accounts.google.com/SignUp)

* Open the file _Airesis/config/application.yml_ and in the field "email service" set the following parameters:

> EMAIL_ADDRESS: "smtp.gmail.com"

> EMAIL_USERNAME: "your-address@gmail.com"

> EMAIL_PASSWORD: "your-password-address"

> MAILER_DEFAULT_HOST: "your-domain"

**Note :** `MAILER_DEFAULT_HOST: "www.airesis.eu"` can also be omitted (indicates localhost).

* Finally, go to the Settings of your Google Account: [https://myaccount.google.com/](https://myaccount.google.com/) and in the "Access" tab, change the setting "Access for app less safe " from "Blocked" to "Allowed".

**Warning**: Gmail imposes a limit of 100 recipients for sending and 500 messages every day. If you exceed this restriction, Google can block your account. Alternatively, you can use an SMTP professional.