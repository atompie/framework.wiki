# Plain PHP objects as EndPoints

AtomPie do not require to extend any class to expose you method to the Web.
Write your code as Plain PHP Object, see example below: 

```php
class Calculator {
   public function divide($number1, $number2) {
       return $number1 / $number2;
   }
}
```

Now expose the method with EndPoint declaration file, name it Calculator.php 
and place it in the EndPoint folder (defined in index.php) and you are ready to go.


```php
<?php
return function(\AtomPie\System\EndPoint $oEndPoint) {
    $oEndPoint->setClassName(Calculator::class);
};
```

Type http://your.server/Calculator.divide?numbre1=1&number2=2 and you'll
get 0.5 as a result. Notice that there are 2 parameters named number1 and number2.
Values from these parameter will be copied to method parameters in function 
divide($number1, $number2).

Not type hint parameters are always copied form the request parameters.

## EndPoint declaration

While bootstrapping you have set the location of EndPoints folder. 
Take a look at index.php and find line where you create new FrameworkConfig
class. 

```php
$oConfig = new FrameworkConfig(
    realpath(__DIR__ . '/EndPoint'),  // folder for endpoint declatations
    "Main" // Default endpoint
);
```

First parameter to that class is a path to end point folder. This is the place 
where you application will look for routing you request. It is kind of 
internal router. 

If you place file named Calculator.php and type the following
url into you browser http://your.server/Calculator.divide framework will read 
Calculator.divide as requested resource and look for it in the endpoints folder.
First it will look for Calculator.php and then for Calculator.divide.php

Then the content of the file will be executed and endpoint will be configured.

For example file Calculator.php

```php
<?php
return function(\AtomPie\System\EndPoint $oEndPoint) {
    $oEndPoint->setClassName(Calculator::class);
};
```

will route the request to class Calculator. You will be able to 
access all public methods of this class. If you would like to limit access
to certain methods name the file Calculator.method_name.php instead of 
Calculator.php


## Json response ###

How about making it an API EndPoint and post data as JSON. 
In order to do so reconfigure response of the endpoint.

Example. 

```php
<?php
return function(\AtomPie\System\EndPoint $oEndPoint) {
    $oEndPoint->setClassName(Calculator::class);
    $oEndPoint->onResponse()
            ->addHeader(Header::CONTENT_TYPE,'application/json');
};
```

Posting to http://your.server/Calculator.divide

```
{
    "number1": 1,
    "number2": 2
}
```

will result as 0.5 in a json response (STATUS: 200 OK).

## EndPoint dependencies

Assume we have the following class

```php
class Calculator {

    private $ClassA;

    public function __construct(Dependency $ClassA) {
        $this->ClassA = $ClassA;
    }

    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

For same reason this class needs an object of type Dependency. It is dependant
on this object. How to expose this class to the web. First we have to create 
object of type Dependency and then we will be able to execute method divide.
 
In order to do so we have to set an context for the class we are exposing.
EndPoint declaration is responsible for that.

You can define a contract. It means that when there is a dependency on
"Dependency" class the function will be executed. This way we set an 
context in which this class can be executed.

```php
<?php
return function(\AtomPie\System\EndPoint $oEndPoint) {
    $oEndPoint->setClassName(Calculator::class);
    $endPoint->onContract(Dependency::class)
            ->fillBy(
                function () {
                    return new Dependency();
                }
            );
};
```

Once you define a contract for Dependency class you can access your Calculator
class. During constructing of this class function:

```
function () {
   return new Dependency();
}
```

will be invoked and the $ClassA variable will be filled with the result.

## EndPoint dependencies constraining

There cases when you would like to constrain dependencies to certain class
methods. In the example below you can find *forClassAndMethod(Dependency::class, 'divide')*
it constrains the dependency to the method 'divide' in class Dependency.

```php
<?php
return function(\AtomPie\System\EndPoint $oEndPoint) {
    $oEndPoint->setClassName(Calculator::class);
    $endPoint->onContract(Dependency::class)
            ->fillBy(
                function () {
                    return new Dependency();
                }
            )->forClassAndMethod(Dependency::class, 'divide');
};
```

If you expose class Calculator that has dependency in __contruct method (example below). 
The above example will not expose this class as it will not inject
Dependency into constructor. 

```php
class Calculator {

    private $ClassA;

    public function __construct(Dependency $ClassA) {
        $this->ClassA = $ClassA;
    }

    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

If you change the Calculator class to:

```php
class Calculator {

    private $ClassA;

    public function divide($number1, $number2, Dependency $ClassA) {
        $this->ClassA = $ClassA;
       return $number1 / $number2;
    }
}
```

It will work as expected.