# Custom dependency via providers

There is also other way to add dependencies. It is via providers.
Create provider class. We do not recommend this way as it is more complicated.

Example below.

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
class UserRepository. Notice that $oConfig is injected by the framework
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
