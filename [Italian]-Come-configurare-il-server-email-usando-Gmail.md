* Per poter utilizzare Gmail come server email, bisogna possedere un'email gmail necessaria allo scopo. Se non se ne è possessori, è possibile crearne una a questo indirizzo: [https://accounts.google.com/SignUp](https://accounts.google.com/SignUp)

* Aprire il file _Airesis/config/application.yml_ e nel campo "email service" impostare i seguenti parametri:

> EMAIL_ADDRESS: "smtp.gmail.com"

> EMAIL_USERNAME: "il-vostro-indirizzo@gmail.com"

> EMAIL_PASSWORD: "la-password-del-vostro-indirizzo-email"

> MAILER_DEFAULT_HOST: "il-vostro-dominio"

**Attenzione:** `MAILER_DEFAULT_HOST: "www.airesis.eu"` può anche essere tralasciato (indica localhost).

* Infine, recarsi nelle Impostazioni del vostro Google Account: [https://myaccount.google.com/](https://myaccount.google.com/) e nella scheda "Accesso" modificate l'impostazione "Accesso per app meno sicure" da "Bloccato" a "Consentito".

**Attenzione**: Gmail impone un tetto di 100 destinatari per invio e 500 messaggi al giorno: se si supera questa restrizione, Google può bloccare il vostro account. In alternativa, è possibile utilizzare un SMTP professionale.