Dependency Injection
====================

If you method is dependent on some other infrastructure as database connection, 
request, session, etc.  you will need a database repository to be injected into
EndPoint method. 

## Injecting global objects

While programming you'll find that some variables are global. That means they should 
be accessible to every EndPoint. AtomPie use global object to access global variables.
The objects correspond to php variables that start with $_. For example $_REQUEST, 
$_SESSION, $_ENV, etc. But we do not like globals, therefore we should use dependency 
injection. Those global objects are part of the framework so they must be injected 
as interface to be sure that the code is not bound with the framework.

## Interfaced globals

In order to inject global object use the following interfaces as type hints 
in EndPoint method parameters. 

| Global variable       | Interface/Class                             |
|:----------------------|:--------------------------------------------|
| Request               | \AtomPie\Web\Boundary\IAmRequest            |
| Response              | \AtomPie\Web\Connection\Http\Response       |
| Session               | \AtomPie\Web\Boundary\IAmSession            |
| Environment variables | \AtomPie\Web\Boundary\IAmEnvironment        |
| Uploaded file         | \AtomPie\Web\Boundary\IUploadFile           |
| Framework Config      | \AtomPie\Boundary\Core\IAmFrameworkConfig   |
| Application Config    | \AtomPie\Boundary\Core\IAmApplicationConfig |
| EndPoint Url          | \AtomPie\Boundary\Core\Dispatch\IProvideUrl |

Notice that some interfaces inherit from sub interfaces. For example 
IAmRequest inherits IHaveHttpMethod, IHaveUrl, IHaveTimeOut, IHaveParams,
IHaveHeaders, IHaveContent. So if you would like to use only some
part of Request functionality you can type hint sub interface.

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

## Custom dependency

Despite global objects developer can create custom objects that can be 
referenced in EndPoints.

Example below shows a custom repository class that we would like to 
inject into EndPoint. It requires $sHost, $sDatabase, $sUser, $sPassword. in its contructor.
It has one method _load_ that will be used in EndPoint.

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

## Global contract fillers

Injecting dependencies by strong typing parameters is not the best
way to handle dependency injection. Injecting dependencies this way forces 
the user to pass strongly defined class.

In the example above you have to pass UserRepository in order to invoke
the EndPoint. If you would like to replace UserRepository with some other
implementation you would have to extend UserRepository and change its behaviour.

Much better way is to inject dependencies by referencing its interface, 
for example UserRepositoryInterface.

```php

interface UserRepositoryInterface {
    public function load();
}

class UserRepository implements UserRepositoryInterface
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
```

This way it would be easier to replace UserRepository implementation with
any other class class that implements UserRepositoryInterface.

EndPoint in this example would look like this. It will type hint interface
"UserRepositoryInterface" not the class itself.

```php
class User {

    /**
     * @Client(ContentType="application/json")
     * @EndPoint(Method="POST", ContentType="application/json")
     */
    public function load(UserRepositoryInterface $userRepo) {
        // TODO use $userRepo here
    }
}
```

As you know many classes can implement UserRepositoryInterface. So we must
define what class should be injected when UserRepositoryInterface is required.
To do so well need to pass so called contract filler into framework configuration.

```php
  // This is the way to define contract filler.
  (new Contract(UserRepositoryInterface::class))
  ->fillBy(UserRepository::class)
```

It will tell the framework what it means to inject UserRepositoryInterface class.
In order to define contract filler pass it to FrameworkConfig in .atompie/boot.php.

```php
/*
     * Return framework config
     */
    return new FrameworkConfig(
        "Hello"
        , new EndPointConfig($oEndPointsNamespaces)
        , new ConfigSwitcher(ProductionConfig::class)
        , $oEnvironment
        , [ // Contract fillers
            (new Contract(UserRepositoryInterface::class))
                ->fillBy(UserRepository::class)
        ]
    );
```

This way all UserRepositoryInterface dependencies will be resolved to
UserRepository class.

## Constrained contract fillers

If you would like to define different contract fillers for each EndPoint
class or even method you can constrain contract fillers the following way.

```php
    (new Contract(UserRepositoryInterface::class))
         ->fillBy(UserRepository::class)
         ->forClass(EndPoint::class)
```

or to constrain it to endpoint method.

```php
    (new Contract(UserRepositoryInterface::class))
         ->fillBy(UserRepository::class)
         ->forClassAndMethod(EndPoint::class, 'methodName')
```

and pass it to FrameworkConfig

```php
/*
     * Return framework config
     */
    return new FrameworkConfig(
        "Hello"
        , new EndPointConfig($oEndPointsNamespaces)
        , new ConfigSwitcher(ProductionConfig::class)
        , $oEnvironment
        , [ // Contract fillers
            (new Contract(UserRepositoryInterface::class))
                ->fillBy(UserRepository::class)
                ->forClassAndMethod(EndPoint::class, 'methodName')
        ]
    );
```

## Contract fillers inheritance

If you define contract fillers the following way:

```php
    [
        
        (new Contract(UserRepositoryInterface::class))
         ->fillBy(UserRepository1::class)
        
        , (new Contract(UserRepositoryInterface::class))
         ->fillBy(UserRepository2::class)
         ->forClassAndMethod(EndPoint::class, 'methodName')
         
    ]
```

All injections of type UserRepositoryInterface will be filled by UserRepository1::class
except injection in method 'methodName' in EndPoint class. It will be filled by 
UserRepository2::class.