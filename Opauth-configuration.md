Instantiation of Opauth class expects a configuration array as input.

Configuration array
-------------------
* `$config = array(`

  * `path` - Path where Opauth is accessed.  
     Begins and ends with '/'  
     eg. if Opauth is reached via http://example.org/auth/, path should be set to '/auth/'  
     if Opauth is reached via http://auth.example.org/, path is '/'  
     _Default value_: '/'
   
* `);`

Samples
--------
 - [Quickstart configuration](https://github.com/uzyn/opauth/blob/master/example/opauth.conf.php.default)

 - [Advanced configuration](https://github.com/uzyn/opauth/blob/master/example/opauth.conf.php.advanced)

<a name="multi"></a>How do I have 2 different Facebook strategy configurations?
------------------------------------------------------------
So, you have 2 separate [Facebook apps](https://developers.facebook.com/apps/), and you would like to define 2 different configurations (`app_id`, `app_secret`, etc) for [Facebook strategy](https://github.com/uzyn/opauth-facebook).

Firstly, you will only need to have a single installation of Facebook strategy.

Next, explicitly set `opauth_strategy` and `opauth_url_name` for one or both of the configurations.

`opauth_strategy` tells Opauth which Strategy to use;  
`opauth_url_name` tells Opauth the URL that points to each of them

For this case, your `Strategy` configuration may look like:

```php
<?php
'Facebook' => array(
  'app_id' => '000000000001',
  'app_secret' => '7e7cad2cc7eebab581643c12bf7e50f8'
),

// Note that the name is different
'SecondFacebookApp' => array(
  'app_id' => '000000000002',
  'app_secret' => '2c7ccb6ca6c763e211fda2f5372feac2',
	
  // Explicitly set these
  'opauth_strategy' => 'Facebook',     // Opauth Strategy to use
  'opauth_url_name' => 'second-app'    // URL-friendly name
)
```

To authenticate user for the first app (`app_id = 000000000001`), direct user to `http://path_to_opauth/facebook`.  
To authenticate user for the second app (`app_id = 000000000002`), direct user to `http://path_to_opauth/second-app`.
