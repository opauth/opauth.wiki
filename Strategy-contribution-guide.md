Before writing your own Opauth strategy, you might want to check out the [[list of strategies]] to see if it is already created, or if the existing one fits your requirement.

To start, you might want to refer to [Google strategy](https://github.com/uzyn/opauth-google) as a guide.

For this example, let's assume that we are creating a strategy for Foo.

1. Naming conventions
----------------------
Name your class `FooStrategy` and extends `OpauthStrategy`.

Suggestion: If you are hosting it on a public GitHub repository, it is suggested that the repository be named `opauth-foo`.

If you are creating a strategy for FooBar, name the class `FooBarStrategy` and the repository `opauth-foobar`.

2. List the configuration requirements
---------------------------------------
There are 3 key configuration types:

`expects` - Compulsory config keys, listed as unassociative arrays
`optionals` - Optional config keys, without predefining any default values.
`defaults` - Optional config keys with respective default values, listed as associative arrays.

Example:

```php
<?php
class FooStrategy extends OpauthStrategy{
    /**
     * Compulsory config keys, listed as unassociative arrays
     */
    public $expects = array('client_id', 'client_secret');
    
    /**
     * Optional config keys, without predefining any default values.
     */
    public $optionals = array(
	    'redirect_uri', 'scope', 'state', 'access_type', 'approval_prompt'
	);
    
    /**
     * Optional config keys with respective default values, listed as associative arrays
     * eg. array('scope' => 'email');
     */
    public $defaults = array(
        'redirect_uri' => '{complete_url_to_strategy}oauth2callback',
        'scope' => 'https://www.googleapis.com/auth/userinfo.profile'
    );
}
```

3. Available properties
-----------------------
The following properties are inherited from OpauthStrategy and might be useful to your when developing your very own strategy.

`$strategy` (protected): Configurations and settings unique to a particular strategy
`$env` (protected): Filtered environmental values from Opauth.

You may list 

work in progress...