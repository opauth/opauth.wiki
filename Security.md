TL;DR
------
Implement your Opauth callback based on [`example/callback.php`](https://github.com/uzyn/opauth/blob/master/example/callback.php)

About Opauth Security
----------------------
As Opauth uses basic HTTP transports during callback, [[data|Auth-response]] integrity may be affected during transit.

As such, to ensure that a user who authenticates with Opauth is who he claims he is, Opauth included a few security features built-in to the main core library.

After 