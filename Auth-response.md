Auth response is the PHP array resulted from successful authentication with Opauth.

Format
------
(TODO)


<a href="error-response"></a>Error response
--------------
Upon authentication error, Opauth sends the following auth response to `callback_url`.

`error` (required)

Credits
-------
Auth response of Opauth is inspired by and modeled to be similar to [OmniAuth's Auth hash](https://github.com/intridea/omniauth/wiki/Auth-Hash-Schema). 