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

##  Interfaced globals

In order to inject global object use the following interfaces as type hints 
in EndPoint method parameters. 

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

## Custom dependency via providers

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