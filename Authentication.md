Airesis uses [Devise](https://github.com/plataformatec/devise) to manage users authentications.

You can use token authentication to get protected resources.
That's a simple example of how to do it:

1. **Client:** HTTP GET /groups/1/proposals/ID_OF_PROTECTED_PROPOSAL.json
2. **Server:** status=401, body={"error": "authentication required"}
3. **Client:** display sign in screen to user
4. **User:** enter username (email address) and password
5. **Client:**  HTTPS POST /tokens.json, body: email=user@emailservice.com&password=userpassword
6. **Server:** status =200, {"token":"ASDERfsfgewrvsa@#$%5"}
7. **Client:** HTTP GET /groups/1/proposals/ID_OF_PROTECTED_PROPOSAL.json?auth_token=ASDERfsfgewrvsa@#$%5
8. **Server:** status=200, show you the ultra secret group proposal

That's it! Just simple and stupid...


### PHP Example
> <?php

> $auth_url = 'https://www.airesis.it/tokens.json';

> $curl = curl_init($auth_url);

> $curl_post_data = array(

>         'email' => 'YOUR_EMAIL',

>         'password' => 'YOUR_PASSWORD'

> );

> curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);

> curl_setopt($curl, CURLOPT_POST, true);

> curl_setopt($curl, CURLOPT_POSTFIELDS, $curl_post_data);

> $curl_response = curl_exec($curl);

> curl_close($curl);

> $decoded = json_decode($curl_response);

> $token = $decoded->token;

> echo 'Your token: ' . $token;

> ?>
