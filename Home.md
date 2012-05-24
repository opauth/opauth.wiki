![Opauth logo](https://github.com/uzyn/opauth.org/raw/master/images/opauth-logo-300px-transparent.png)

Opauth is a multi-provider authentication framework for PHP, inspired by [OmniAuth for Ruby](https://github.com/intridea/omniauth).

**Current version:** 0.2.0

Installation
------------------
There are 2 ways on how you can install Opauth on your PHP application.

###i. Via Composer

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

###ii. Manual download

Download Opauth ([ZIP](https://github.com/uzyn/opauth/zipball/master)) and unzip it.

Download additional [strategies](https://github.com/uzyn/opauth/wiki/List-of-strategies) and place them in directories at `path_to_opauth/Strategy`.  
Remember to name the directory name as `Strategy`. For example, place [Facebook strategy](https://github.com/uzyn/opauth-facebook) files in `path_to_opauth/Strategy/Facebook` so that `FacebookStrategy.php` can be found at `path_to_opauth/Strategy/Facebook/FacebookStrategy.php`.

If you prefer `git clone`, you can simply run the following without worrying about renaming:

```bash
cd path_to_opauth/Strategy
git clone git://github.com/uzyn/opauth-facebook.git Facebook
```

*Note:* You can have `Strategy/` directory anywhere in your system. All you have to do is explicitly define `strategy_dir` in your Opauth configuration.


See also
--------

- [List of strategies](https://github.com/uzyn/opauth/wiki/List-of-strategies)
- [Opauth configuration](https://github.com/uzyn/opauth/wiki/Opauth-configuration)
  - [Guide to multiple configurations for a single strategy](https://github.com/uzyn/opauth/wiki/Opauth-configuration#wiki-multi)
- [Auth response](https://github.com/uzyn/opauth/wiki/Auth-response)
- [Opauth on PHP frameworks](https://github.com/uzyn/opauth/wiki/Opauth-on-PHP-frameworks)
- [Strategy contribution guide](https://github.com/uzyn/opauth/wiki/Strategy-Contribution-Guide)