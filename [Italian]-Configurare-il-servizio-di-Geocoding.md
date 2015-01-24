Il servizio GEOSPATIAL_NAME viene utilizzato per geolocalizzare gli utenti nel momento in cui si registrano ad Airesis, sfruttando il servizio: [http://www.geonames.org/](http://www.geonames.org/). Il parametro 'username' è necessario per ogni richiesta che Airesis fa al server di geonames.

1. Registrarsi al servizio attraverso il seguente indirizzo: [http://www.geonames.org/login](http://www.geonames.org/login)

2. Riceverai una mail con un link di conferma e dopo aver confermato l'e-mail è necessario abilitare l'account per il webservice tramite questo indirizzo: [http://www.geonames.org/manageaccount](http://www.geonames.org/manageaccount)

3. A questo punto, bisogna inserire l'username del vostro account Geonames nel parametro GEOSPATIAL_NAME del file application.yml di Airesis in questo modo

> GEOSPATIAL_NAME: "inserisci qui l'username"