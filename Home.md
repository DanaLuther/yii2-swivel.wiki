# Yii Extension for Zumba ***Swivel***

This plugin provides the necessary elements for using Swivel in a Yii 2.0+ Application.

This plugin is based on the zumba/swivel-cake plugin.

### Composer Installation
This package is available for installation via composer:
`composer require "dhluther/yii2-swivel":"~1"`

### Configuration for Yii Component:

```php
 'swivel' => [ 
 	'class'=>'dhluther\swivel\SwivelComponent' 
 ],
```

### Access from the application
```php
// If the user has the feature behavior bucket enabled, use the testFeature.New.Something behavior,
// else use the default
Yii::$app->swivel->forFeature( 'testFeature' )
	->addBehavior('New.Something', [$this,'doSomethingB'], $args)
	->defaultBehavior([$this, 'doSomethingA'], $args )
	->execute();

// If the user has the feature behavior bucket enabled, use the first callable,
// else use the second callable (default)
Yii::$app->swivel->invoke('testFeature.New.Something', [$this,'doSomethingB'],[$this, 'doSomethingA']);
```

Make sure that your bootstrap file is set to properly include the composer autoloader. This extension assumes that 
your vendor directory is under the protected folder, so if that is not the case, please make sure you adjust the 
paths accordingly in the require and configuration options.

In the index.php bootstrap:
```php
require(__DIR__ . '/../vendor/autoload.php');
```

#### The ***Swivel*** Libraries 

https://github.com/zumba/swivel 

https://github.com/zumba/swivel-cake