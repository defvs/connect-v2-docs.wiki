The API uses a Cookie to authenticate you. Once logged-in, you will receive a ``connect.sid`` cookie which you will need to store and send with each request for your session to be authenticated.

``cid`` is under the ``connect.monstercat.com`` domain. It lasts a month from its creation. It is HttpOnly and Secure with SameSite=None.

## Login: POST ``/signin``

Login using a JSON containing username and password

### JSON Parameters

- ``email``: User login email
- ``password``: cleartext version of the password. Please send using HTTPS for security, and don't log it in clear, thank you.

### Result

- ``204 No Content``: Login succesful
- ``209``: 2FA required
- ``500 Internal Server Error``: Probably wrong credentials. Returns an Error JSON Object, see [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object).

## Logout: POST ``/signout``

Logs you out, changing your connect.sid to a non-linked one (no account, not logged in).

### Result

- Always ``204 No Content``, whether you were logged out or already not logged in.

## 2FA Authorization: POST ``/signin/token``

Authorize using a JSON containing a 2FA token.

### JSON Parameters

- ``token``: The 2FA token from the Authy app

### Result

- ``204 No Content``: Login succesful
- ``500 Internal Server Error``: Probably wrong token. Returns an Error JSON Object, see [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object).

## Resend 2FA token: POST ``/signin/token/resend``

Resends a notification to your Authy app to get your 2FA token.

### Result

- ``200 OK``: Resend successful
- ``500 Internal Server Error``: You probably tried to resend without [Logging in](#login-post-signin) first. Returns an Error JSON Object, see [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object).