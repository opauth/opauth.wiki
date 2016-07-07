Opauth works well with other PHP frameworks.

Available Opauth plugins
-------------------------
- [CakePHP](https://github.com/uzyn/cakephp-opauth) (maintained by [uzyn](https://github.com/uzyn))
- [CodeIgniter](https://github.com/destinomultimedia/ci_opauth) (maintained by [destinomultimedia](https://github.com/destinomultimedia))
- [CodeIgniter](https://github.com/mcatm/Opauth-Plugin-for-Codeigniter) (maintained by [mcatm](https://github.com/mcatm))
- [FuelPHP](https://github.com/andreoav/fuel-opauth) (maintained by [andreoav](https://github.com/andreoav/))
- [Laravel] (https://github.com/FakeHeal/opauth-laravel) (maintained by [fakeheal](https://github.com/FakeHeal))
- [PrestaShop] (https://github.com/Onasusweb/PrestaShop-Opauth) (maintained by [Onasusweb] (https://github.com/Onasusweb))
- [Silex](https://github.com/icehero/silex-opauth) (maintained by [icehero](https://github.com/icehero/))
- [Yii Framework](https://github.com/kahwee/yii-opauth) (maintained by [kahwee](https://github.com/kahwee))
- [Zend Framework 2](https://github.com/lorenzoferrarajr/LfjOpauth) (maintained by [lorenzoferrarajr](https://github.com/lorenzoferrarajr))
- [Kohana 3.3.x](https://github.com/Bodom78/kohana-kopauth) (maintained by [Bodom78](https://github.com/Bodom78))
- [Symfony2](https://github.com/damianociarla/DCSOpauthBundle) (maintained by [damianociarla](https://github.com/damianociarla))
- [Symfony2 integration with FOSUserBundle](https://github.com/damianociarla/DCSOpauthFOSUBBundle) (maintained by [damianociarla](https://github.com/damianociarla))

Requested plugins
-----------------
- WordPress
- Drupal
- Zend Framework
- Symfony2 Bundle
- Slim Framework
- Phalcon
- Laravel 5

Edit and add to this list to make a request.

Using vanilla (plain) PHP?
-------------------------
Refer to the [example/ in Opauth](https://github.com/uzyn/opauth/tree/master/example) on how you can implement Opauth on your vanilla PHP project.

Or refer to the [[wiki|Home]] for more in-depth details.

<a name="plugin-guideline"></a>Guideline to authoring an Opauth plugin
---------------------------------------
This article acts as a quick & basic guideline on developing Opauth plugin for other frameworks, eg. CakePHP or WordPress.

The points below are listed not in any sequential orders and only acts as recommendations. Refer to [CakePHP-Opauth](https://github.com/uzyn/cakephp-opauth) for reference when in doubt.

0. Assuming you are developing a plugin for Bar Framework.

1. Name your GitHub package `bar-opauth`.  
   This ordering, along with Opauth strategy package naming convention, eg. `opauth-facebook`, shows where Opauth stands when being used together. For insance, `bar-opauth` and `opauth-facebook`, when combined together, makes `bar-opauth-facebook` and shows that Opauth is in the middle, interfacing between Bar Framework and Facebook authentication.

2. Do not include Opauth package unless absolutely necessary. Submodule it, or even better, [include it via Composer](https://packagist.org/packages/opauth/opauth).  
   You can, then, make a zip package containing the submoduled Opauth core as an easy download for non-Git users.

3. Do not include Opauth strategies.  
   If feasible, include an _obvious_ `Strategy/` directory for users to place Opauth strategies.

4. Your plugin should handle:
   - Loading of Opauth configs, with proper paths set for your plugin.
   - Instantiation of Opauth.
   - Routing of traffic to Opauth.
   - Handling of callback.  
   - If possible, validate auth response at plugin level before passing it back to application.  
   - Auth response to be passed back to application.

5. Include instructions, typically a README, on how to install and use your plugin, especially on how to expect auth response.

6. Announce your creation or your intention at [Opauth Google groups](https://groups.google.com/group/opauth).