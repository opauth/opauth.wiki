![Opauth logo](https://raw.githubusercontent.com/opauth/opauth.github.io/master/images/opauth-logo-300px-transparent.png)

Opauth is a multi-provider authentication framework for PHP.

**Current version:** 0.4.3

[1.0 Alpha docs](https://github.com/opauth/opauth/wiki/version-1.0)

<a name="Installation"></a>Installation
------------------
Pick and choose your favorite installation method:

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

### ii. Manual download

Download Opauth ([ZIP](https://github.com/opauth/opauth/zipball/master)) and unzip it.

Download additional [strategies](https://github.com/opauth/opauth/wiki/List-of-strategies) and place them in directories at `path_to_opauth/Strategy`.  
Remember to name the directory name as the actual name of the strategy. For example, place [Facebook strategy](https://github.com/opauth/facebook) files in `path_to_opauth/Strategy/Facebook` so that `FacebookStrategy.php` can be found at `path_to_opauth/Strategy/Facebook/FacebookStrategy.php`.

If you prefer `git clone`, you can simply run the following without worrying about renaming:

```bash
cd path_to_opauth/Strategy
git clone git://github.com/opauth/facebook.git Facebook
```

*Note:* You can have `Strategy/` directory anywhere in your system. All you have to do is explicitly define `strategy_dir` in your [[Opauth configuration]].

### iii. As plugin on other PHP frameworks
If you are using any of the following PHP frameworks, you can install Opauth as a plugin or extension. Follow the instructions at the respective packages:

- [CakePHP](https://github.com/uzyn/cakephp-opauth) (maintained by [uzyn](https://github.com/uzyn))
- [CodeIgniter](https://github.com/destinomultimedia/ci_opauth) (maintained by [destinomultimedia](https://github.com/destinomultimedia))
- [CodeIgniter](https://github.com/mcatm/Opauth-Plugin-for-Codeigniter) (maintained by [mcatm](https://github.com/mcatm))
- [FuelPHP](https://github.com/andreoav/fuel-opauth) (maintained by [andreoav](https://github.com/andreoav/))
- [Laravel] (https://github.com/FakeHeal/opauth-laravel) (maintained by [fakeheal](https://github.com/FakeHeal))
- [PrestaShop] (https://github.com/Onasusweb/PrestaShop-Opauth) (maintained by [Onasusweb] (https://github.com/Onasusweb))
- [Silex](https://github.com/icehero/silex-opauth) (maintained by [icehero](https://github.com/icehero/))
- [Yii Framework](https://github.com/kahwee/yii-opauth) (maintained by [kahwee](https://github.com/kahwee))
- [Zend Framework 2](https://github.com/lorenzoferrarajr/LfjOpauth) (maintained by [lorenzoferrarajr](https://github.com/lorenzoferrarajr))
- [TYPO3 Flow](https://github.com/hfrahmann/Hfrahmann.Opauth) (maintained by [hfrahmann](https://github.com/hfrahmann))
- [Symfony2](https://github.com/damianociarla/DCSOpauthBundle) (maintained by [damianociarla](https://github.com/damianociarla))
- [Symfony2 integration with FOSUserBundle](https://github.com/damianociarla/DCSOpauthFOSUBBundle) (maintained by [damianociarla](https://github.com/damianociarla))

Made a plugin? Edit this wiki and add yours!

<a name="Using-Opauth"></a>Using Opauth
------------
1. Load [[Opauth configuration]] as an array.  

2. Instantiate Opauth by passing the configuration.
```php
<?php
require 'path_to_opauth/Opauth.php';
$Opauth = new Opauth( $config );
```

3. Direct all authentication traffic to the Opauth instance.  

   You may want to use the included [`.htaccess`](https://github.com/opauth/opauth/blob/master/example/.htaccess) in `example/` for this, or via Router in your PHP framework.  

   Alternatively, you can explicitly pass in a `request_uri` in Opauth configuration to "simulate" a request.

4. Implement callback to expect [[auth response]].  
   Refer to [`example/callback.php`](https://github.com/opauth/opauth/blob/master/example/callback.php) on how you should handle auth response. 

All of the above are also implemented as an example in the `example/` directory for your reference.