### 1 - Cloudfront per gli assets

1. Vai alla pagina: [https://aws.amazon.com/it/cloudfront/](https://aws.amazon.com/it/cloudfront/) e registra un nuovo account inserendo tutti i dati richiesti, oppure accedi con il tuo account esistente se ne possiedi già uno.

2. Una volta completata la registrazione o l'accesso al tuo account, vai alla Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home)

3. Clicca **Cloudfront** e poi clicca **Create Distribution**, infine clicca **Get Started** nella sezione Web.

4. Nel campo **Origin Domain Name** inserisci l'URL del tuo sito web, in seguito clicca **Create Distribution** in fondo alla pagina.

5. Attendi che dia come Status **Deployed**, poi copia il **Domain Name** (esempio: abcdef.cloudfront.net) nel campo `ASSETS_HOST: "domainname.cloudfront.net"` del file config/applicazion.yml.

### 2 - Cloudfront per le risorse

1. Accedi nuovamente alla tua Amazon Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home).

2. Clicca **Cloudfront** successivamente clicca **Create Distribution**, infine clicca **Get Started** nella sezione Web.

3. Clicca nel campo **Origin Domain Name** e seleziona il tuo Amazon S3 Bucket che usi per Airesis, successivamente clicca su **Create Distribution** in fondo alla pagina.

4. Attendi che dia come Status **Deployed**, poi copia il **Domain Name** (esempio: abcdef.cloudfront.net) nel campo `AWS_ALIAS: "static.yourwebsite.com"` del file config/applicazion.yml.