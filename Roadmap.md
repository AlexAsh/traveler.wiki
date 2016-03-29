## [DONE] v0.1.0

 - ### [DONE] create simple routing composer package
    * map requests like `HTTPMETHOD /foo/bar[/]?a0=x0&...&an=xn` to `FooController::httpmethodBar(x0, ..., xn)`
    * validate requests
    * make composer package
    * start change log
    * make 100% unit test coverage

 - ### [DONE] automate local quality assurance
    * **phing**: automate PSR2-compatibility checking, syntax checking, and test running
    * **phpcs**: check src/ code PSR2-compatibility
    * **php -l**: check syntax

 - ### [DONE] use remote qa tools
    * **travis-ci**: check project against multiple php versions
    * **codeclimate**, **sensiolabs insight**: measure project quality

 - ### [DONE] fully qualified controller class name routing
    * map uri path segments to namespaces
    * look for controller across multiple namespaces
    * map uri path segments to packages and subpackages
    * support multiword uri path segments (e.g. `GET /foo-bar/baz` to `FooBarController::getBaz`, not `Foo\BarController::getBaz` or `Foo-barController::getBaz`)
