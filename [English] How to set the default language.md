The default language is English. This is defined in `application.rb`

as any other Rails Application with the following string:

`config.i18n.default_locale = :en`

You can change the following line to any other language available. Some examples:

`config.i18n.default_locale = :'it-IT'`

`config.i18n.default_locale = :'fr-FR'`

`config.i18n.default_locale = :'de-DE'`

Airesis detected the localization of the application from the domain in which is running and, if it does not recognize the domain, fallbacks to the default language.

If you are running on [http://localhost:3000](http://localhost:3000) the default language will be used.

If you define some domains on /etc/hosts you can try how Airesis acts with different domains also in development. An example can be:

> 127.0.0.1 www.airesisdev.it

> 127.0.0.1 www.airesisdev.eu

> 127.0.0.1 www.airesisdev.fr

You can then develop following http://www.airesisdev.it:3000 to see the application localized in Italian.