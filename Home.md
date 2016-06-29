AtomPie
========

AtomPie is a component based, controller-less framework. What it means?
We are trying to establish new paradigm for web application architecture and 
get rid or MVC as we know it. 

Use composer to install sample project
======================================

To install sample project type:

> php composer.phar create-project --stability=dev --prefer-dist atompie/project

Framework for framework agnostic programmers
============================================

AtomPie is a framework for framework agnostic programmers. If you do not 
want to be enslaved by any framework use AtomPie. It will not bind you code
with itself. You will be able to move quickly to any other framework if 
you wish to do so.  

Idea behind the framework
=========================

I have been programming in PHP over 15 years and I was lacking framework that
would be very simplistic and allow me to separate application code from 
the framework. If that was possible I would like to use framework only for the
purpose of exposing the application to the web without it being coupled with the
framework internal functions/helpers. 

One day I wrote down how I see micro-framework responsibilities. 
I came up with the following list.

Micro-framework should:

 * be separated from application core
 * expose application methods to the web.
 * be data format agnostic. That means it allows communication in 
   different forms such as: JSON, XML, CLI params, Web request params 
   without major change in code.
 * inject dependent object.
 * handle different configuration files.

Any other functionality should be handled by framework-agnostic composer 
packages.

AtomPie example of use
======================

## Application separation ##

We propose to separate in different folders framework bootstrapping files 
and application classes. 

Alter running 

> php composer.phar create-project --stability=dev --prefer-dist atompie/project

you will get a scaffold for you new project. Notice that there are two folders.
"Application" folder is intended to hold application files. While "Framework"
holds framework bootstrapping. Please do not put any application class into 
Framework folder.

## Plain PHP objects as EndPoints ##

AtomPie do not require to extend any class to expose you method to the Web.
Write your code as Plain PHP Object, see example below: 

```php
class Calculator {
   public function divide($number1, $number2) {
       return $number1 / $number2;
   }
}
```

Now annotate the method with @EndPoint and you are ready to go.

```php
class Calculator {
    /**
     * @EndPoint()
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

Type http://your.server/Calculator.divide?numbre1=1&number2=2 and you'll
get 0.5 as a result.

## Json response ###

How about making it an API EndPoint and post data as JSON. Try this. 

```php
class Calculator {
    /**
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

Posting to http://your.server/Calculator.divide

```
{
    "number1": 1,
    "number2": 2
}
```

will result as 0.5 in a json response (STATUS: 200 OK).

## Client request handling ###

### Request parameters ###

Passing request params to the endpoint is as easy as defining endpoint parameters.
Parameter should not be type hint. Parameter name must be the same as 
request parameter.

### Request headers ###

Headers can be handled by injecting request object. To do so type hint your
endpoint variable with interface IAmRequest, e.g.

```php
use AtomPie\Web\Boundary\IAmRequest;

class Calculator {
    /**
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2, IAmRequest $request) {
        $header = $request->getHeader('Accept');
        return $header->getValue();
    }
}
```

Some frequent functionality can be used by annotating the endpoint. 
For example if you want to be sure that client (e.g. browser) accepts 
json content annotate method with @Client.

```php
class Calculator {
    /**
     * @Client(Accept="application/json")
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function divide($number1, $number2) {
       return $number1 / $number2;
    }
}
```

### Error handling ###

Errors and exceptions that occur in EndPoints will change the response
status form 200 OK to 500 Internal Server Error. 

For example if you pass wrong parameters to divide endpoint, e.g. number2 
as 0. Division by zero error will be raised and status will change to 
500 Internal Server Error. and json serialized exception will be sent. 

```json
{
    "number1": 1,
    "number2": 0
}
```

Some errors may change status to different statuses. For example passing
wrong EndPoint class or method will result in status 404 Not Found being 
sent. 

Dependency Injection
====================

If you method is dependent on some other infrastructure as database connection, 
request, session, etc.  you will need a database repository provider, for example 
UserRepositoryProvider. 

Note that it depends on some configuration. It will be injected automatically during
dependency configuration.

## Global objects ##

While programming you'll find that some variables are global. That means they should 
be accessible to every EndPoint. AtomPie use global object to access global variables.
The objects correspond to php variables that start with $_. For example $_REQUEST, 
$_SESSION, $_ENV, etc. But we do not like globals, therefore we should use dependency 
injection. Those global objects are part of the framework so they must be injected 
as interface to be sure that the code is not bound with the framework.

##  Interfaced globals ## 

In order to inject global object use the following interfaces as type hints in EndPoint 
parameters. 

| Global variable       | Interface/Class                             |
|:----------------------|:--------------------------------------------|
| Request               | \AtomPie\Web\Boundary\IAmRequest            |
| Session               | \AtomPie\Web\Boundary\IAmSession            |
| Framework Config      | \AtomPie\Boundary\Core\IAmFrameworkConfig   |
| Application Config    | \AtomPie\Boundary\Core\IAmApplicationConfig |
| Environment variables | \AtomPie\Web\Boundary\IAmEnvironment        |
| Response              | \AtomPie\Web\Connection\Http\Response       |
| Uploaded file         | \AtomPie\Web\Boundary\IUploadFile           |
| EndPoint Url          | \AtomPie\Boundary\Core\Dispatch\IProvideUrl |

To inject global object type hint it in EndPoint parameter. 
See example below.

```php
use AtomPie\Web\Boundary\IAmRequest;
use AtomPie\Web\Connection\Http\Header;

class User {

    /**
     * @EndPoint()
     */
    public function load(IAmRequest  $request) {
        $request->getHeader(Header::CONTENT_TYPE);
    }
}
```

## Custom dependency ##

Despite global objects developer can create custom objects that can be 
referenced in EndPoints.

Example below shows a custom repository class that we would like to 
inject into EndPoint. It requires $sHost, $sDatabase, $sUser, $sPassword.
It has one method load that will be used in EndPoint.

```php
namespace Example\Repository\MySql {

    use AtomPie\Boundary\Core\IAmApplicationConfig;
    use Example\Repository\Boundry\DatabaseInterface;
    use Example\Repository\Infrastructure\MySql\Database;

    class UserRepository
    {
        /**
         * @var DatabaseInterface
         */
        private $oDatabase;

        public function __construct($sHost, $sDatabase, $sUser, $sPassword)
        {
            $oDatabase = new Database(
                $sHost,
                $sDatabase,
                $sUser,
                $sPassword
            );
            
            $this->oDatabase = $oDatabase;
        }

        public function load()
        {
            return $this->oDatabase->query(' Sql goes hehe...');
        }

        public static function __build(IAmApplicationConfig $oConfig)
        {
            return new UserRepository(
                $oConfig->mysqlHost,
                $oConfig->mysqlDatabase,
                $oConfig->mysqlUser,
                $oConfig->mysqlPassword);
        }
    }

}

```

In order to inject this class you need to tell the framework how it should be 
build. To do so, create a static factory method __build. 

Method __build will be invoked if UserRepository is injected into EndPoint.

Obviously __build in order to return UserRepository object requires $sHost, 
$sDatabase, $sUser, $sPassword to connect to the database. 
This data is defined in config file. And config is a global object. 
Global objects can be injected into __build factory methods as well.

Notice that __build method has param IAmApplicationConfig $oConfig which is 
auto injected during UserRepository injection into EndPoint.

## Custom dependency via providers ##

There is also other way to add dependencies. It is via providers.
Create provider class. Example below.

```php
class UserRepositoryProvider
{
    public function provide(IAmApplicationConfig $oConfig)
    {
        return new UserRepository(
            $oConfig->mysqlHost,
            $oConfig->mysqlDatabase,
            $oConfig->mysqlUser,
            $oConfig->mysqlPassword);
    }
}
```

Create dependency trait. It describes where the provider should be injected.
For example UserDependency defines that for method load if you add
parameter UserRepository it will run UserRepositoryProvider that provides
class UserRepository. Notice that $oConfig if injected by the framework
as it is a global variable that no provider in the application can deliver without
referencing the global dependency injection container. This way application is
still not touching the framework.

```php
    trait UserDependency
    {
        public function __dependency()
        {

            $oProvider = new UserRepositoryProvider();

            return [
                'load' => [  // Method name
                    UserRepository::class => // Type hint
                        /**
                         * @singleton
                         */
                        function (IAmApplicationConfig $oConfig) use ($oProvider) {
                            return $oProvider->provide($oConfig); // Dependency provider
                        },
                ]
            ];
        }
    }
```

Finally apply trait to your application class.

```php
class User {

    use UserDependency
    
    /**
     * @Client(ContentType="application/json")
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function load(UserRepository $userRepo) {
        // TODO use $userRepo here
    }
}
```

### Request parameter validation ###

Param validation should be divided into two types of validations.
First is type validation, Second is business validation. Lets assume
write application for adults and we take param age. 

Age has some invariant features such as:

 # It should be integer
 # It should be greater then 0
 
This validation can be called type validation or invariants of type Age.

Other validation can be business rule that does not allow people under 18 
to access your page. I assume that this business rule is applied can change.
Sometimes people over 16 can view your page, sometimes they can not. 
What I want to show it that validation can be business rule and not always
is should be executed on the param level.

Let's code validation of invariant rules.

First create value object Age. It takes age and validates it during
object construction. Implement static method __build in order to 
inject object into EndPoint. 

```php
class Age {

    /**
     * @var int
     */
    private $age;
    
    /**
     * @var string
     */
    private $unit;

    public function __construct($age, $unit = 'year') {
        
        // Validation 
        
        if(!is_int($age)) {
            throw new \Exception('Age must be integer.');
        }
        
        if($age<0) {
            throw new \Exception('Age can not be less then 0');
        }
        
        $this->age = $age;
        $this->unit = $unit;
    }
    
    public function getAge() {
        return $this->age;
    }
    /**
     * @return string
     */
    
    public  function getUnit()
    {
        return $this->unit;
    }
    
    public function __toString() {
        return $this->age.' '.$this->unit;
    }
    
    /**
     * Builds age param during injection.
     * @param $age
     * @return Age
     */
    public static function __build($age) {
        return new Age($age);
    }
}
```
Write EndPoint that uses Age value object.

```php
class EndPoint {
    public function checkAge(Age $age) {
        return $age->getAge();
    }
}
```

Go to [content](documentation/Index.md)

