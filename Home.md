![Opauth logo](https://github.com/uzyn/opauth.org/raw/master/images/opauth-logo-300px-transparent.png)

Opauth is a multi-provider authentication framework for PHP, inspired by [OmniAuth for Ruby](https://github.com/intridea/omniauth).

**Current version:** 0.2.0

Installation
------------------
There are 2 ways on how you can install Opauth on your PHP application.

### i. Via Composer
[Composer](http://getcomposer.org) is a dependency manager for PHP.

To install Opauth core only, include `opauth/opauth` to your `composer.json`:
```json
{
    "require":{
        "opauth/opauth": "*"
    }
}
```

Opauth requires strategies to work.
We suggest that you add these packages as well for Facebook, Google and/or Twitter authentication support.
```json
{
    "require":{
        "opauth/opauth": "*",
        "opauth/facebook": "*",
        "opauth/google": "*",
        "opauth/twitter": "*"
    }
}
```

Run `php composer.phar install`





See also
--------

- [List of strategies](https://github.com/uzyn/opauth/wiki/List-of-strategies)
- [Opauth configuration](https://github.com/uzyn/opauth/wiki/Opauth-configuration)
  - [Guide to multiple configurations for a single strategy](https://github.com/uzyn/opauth/wiki/Opauth-configuration#wiki-multi)
- [Auth response](https://github.com/uzyn/opauth/wiki/Auth-response)
- [Opauth on PHP frameworks](https://github.com/uzyn/opauth/wiki/Opauth-on-PHP-frameworks)
- [Strategy contribution guide](https://github.com/uzyn/opauth/wiki/Strategy-Contribution-Guide)