La lingua predefinita è l'Inglese. Questo è definito nel file `application.rb` 

come qualsiasi altra applicazione Rails con la seguente stringa:

`config.i18n.default_locale = :en`

È possibile modificare la seguente riga per qualsiasi altra lingua disponibile. Ecco alcuni esempi:

`config.i18n.default_locale = :'it-IT'`

`config.i18n.default_locale = :'fr-FR'`

`config.i18n.default_locale = :'de-DE'`

Airesis rileva la localizzazione dell'applicazione dal dominio su cui è in esecuzione, e se non riconosce il dominio, utilizza la lingua predefinita.

Se si sta eseguendo Airesis su [http://localhost:3000/](http://localhost:3000/) verrà utilizzata la lingua predefinita.

Se si definiscono alcuni domini su /etc/hosts si può visionare come agisce Airesis sui domini diversi anche in fase di sviluppo. Un esempio può essere:

> 127.0.0.1 www.airesisdev.it

> 127.0.0.1 www.airesisdev.eu

> 127.0.0.1 www.airesisdev.fr

È quindi, ad esempio, possibile inserire [http://www.airesisdev.it:3000/](http://www.airesisdev.it:3000/) per vedere l'applicazione localizzata in italiano.