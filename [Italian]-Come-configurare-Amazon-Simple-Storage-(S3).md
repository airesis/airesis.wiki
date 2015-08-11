1. Recarsi alla pagina: [http://aws.amazon.com/s3/](http://aws.amazon.com/s3/) e registrare un nuovo account inserendo tutti i dati oppure accedi se ne possiedi già uno.

2. Dopo aver correttamente registrato l'account recarsi nella Console: [https://console.aws.amazon.com/console/home](https://console.aws.amazon.com/console/home)

3. Cliccare "Create Bucket", inserire un nome ed impostare la località desiderata, infine cliccare "Create".

4. Copiare il nome del Bucket appena creato nel campo `AWS_BUCKET: "_nomebucket_"` del file application.xml di Airesis.

5. Dalla Console recarsi nel menù utente in alto a sinistra e selezionare "Security Credentials".

6. Nella pagina appena aperta selezionare "Access Keys (Access Key ID and Secret Access Key)" ed in seguito selezionare "Create New Access Key".

7. Inserire rispettivamente "Access Key ID" nel campo `AWS_ACCESS_KEY_ID: "_idgenerato_"` ed "Secret Access Key" nel campo `AWS_SECRET_ACCESS_KEY: "_secretgenerato_"` del file application.xml di Airesis.