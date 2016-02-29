## Installation

`composer require alexash-php/traveler`

## Getting started

Use this in your bootstrap:

```
require_once 'vendor/alexash-php/traveler/bootstrap/bootstrap.php'

// Namespace of your controllers
$namespace = 'Controllers\\Namespace';
$router = getTravelerDiContainer($namespace)->get('Traveler\\Router');
```

And this, when you ready to routing:
```
use Zend\Diactoros\Uri;

// These http method and uri are here for sake of example,
// it's up to you, how to get them (superglobals, PSR7 abstractions, etc.)
$httpMethod = 'GET';
$uri = new Uri('http://example.com/foo/bar/?a=baz&b=qux');

// Get Controller invoker
$invoker = $router->route($uri, $httpMethod);

// Invoke controller Controllers\Example\FooController::getBar('baz', 'qux')
// and obtain result
$result = $invoker();
```

Mapping examples:

```
GET /foo/bar/?a=baz&b=qux -> Controllers\Example\FooController::getBar('baz', 'qux')

GET /foo/?a=baz&b=qux -> Controllers\Example\FooController::getDefault('baz', 'qux')

GET /?a=baz&b=qux -> Controllers\Example\DefaultController::getDefault('baz', 'qux')

INVALIDMETHOD /foo/bar/?a=baz&b=qux -> throws DomainException
```

Default supported http methods are:
`'GET', 'HEAD', 'POST', 'PATCH', 'PUT', 'DELETE', 'LINK', 'UNLINK', 'OPTIONS'`


## Tweaking

 - For tweaking DI container look at `bootstrap/bootstrap.php`

 - You can also construct router yourself:
```
use Traveler\Router;
use Traveler\Parsers\UriParser;
use Traveler\Guessers\ControllerGuesser;
use Traveler\Validators\UriValidator;
use Traveler\Invokers\ControllerInvoker;
 
$controllerNamespace = 'Example\\Namespace';
$controllerInvoker = new ControllerInvoker();
$controllerGuesser = new ControllerGuesser($controllerNamespace, $controllerInvoker);

$validator = new UriValidator();
$uriParser = new UriParser($validator);

$this->router = new Router($uriParser, $controllerGuesser);
```

 - You can change supported http methods, default controller class, and default action:
```
$controllerGuesser->setDefaultMethodSegment('earth');
// GET /foo/?a=baz&b=qux -> Controllers\Example\FooController::getEarth('baz', 'qux')

$controllerGuesser->setDefaultClassSegment('sun');
// GET /?a=baz&b=qux -> Controllers\Example\SunController::getEarth('baz', 'qux')

$controllerGuesser->setSupportedHttpMethods(['MILKYWAY', 'QUASAR']);
// MILKYWAY /foo/bar/?a=baz&b=qux -> Controllers\Example\FooController::milkywayBar('baz', 'qux')
// QUASAR /foo/bar/?a=baz&b=qux -> Controllers\Example\FooController::quasarBar('baz', 'qux')
// GET /foo/bar/?a=baz&b=qux -> throws DomainException
```

 - You can get controller class, action, and params. After invoking, controller object also avaiable:
```
$class = $invoker->getClass();
// Controllers\Example\FooController

$method = $invoker->getMethod();
// getBar

$params = $invoker->getParams();
// ['a' => 'baz', 'b' => 'qux']

$result = $invoker();

$object $invoker->getControllerObject();
// instanse of Controllers\Example\FooController
```

 - Also you can create your own implementation of the particular module and use this library with it - just implement a corresponding interface:
    * Traveler\Guessers\ControllerGuesserInterface
    * Traveler\Invokers\ControllerInvokerInterface
    * Traveler\Parsers\UriParserInterface
    * Traveler\Validators\UriValidatorInterface
