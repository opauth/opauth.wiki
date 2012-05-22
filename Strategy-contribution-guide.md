**THIS PAGE IS OUTDATED. To be updated soon with the release of Opauth v0.1.0**

So you want to develop an Opauth strategy.

## Template

Basic template for creating a strategy called `Foo`

```php
<?php
class Foo extends OpauthStrategy{
	
/**
 * Compulsory config keys, listed as unassociative arrays
 * eg. array('app_id', 'app_secret');
 */
	public $expects = array();
	
/**
 * Optional config keys with respective default values, listed as associative arrays
 * eg. array('scope' => 'email');
 */
	public $defaults = array();
	
	public function __construct(&$Opauth, $strategy){
		parent::__construct($Opauth, $strategy);
	}
	
/**
 * Auth request
 */
	public function request(){
		// Perform your authentication magic
		
		
		/**
		 * Upon successful authentication:
		 *
		 * 1. Sets response to $this->auth
		 * 2. Calls $this->callback();
		*/
	}
}		
```