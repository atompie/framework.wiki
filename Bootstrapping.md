# Bootstrapping

Bootstrapping is the process of starting your application through framework.

It consists of the following steps:

| Step name                  | Description                                    |
|:---------------------------|:-----------------------------------------------|
|Enviroment and Context setup | Set-ups environment variables and run time context. Enviroment class is constructed. It consists of Request, Response, Session, EnvVariables, etc. Context extends Environment and modifies response if you would like it to return json content for instance. Defines dependency injection contract, etc.          |
|Dispatch manifest creation | Creates a class that describes where the request should be dispatched. It splits the request into endpoint class and endpoint method. Dispatch mainfest consist of EndPoinSpec and EventSpec.                                      |
| Dispatch                  | It dispatches request to the endpoint. During dispatch it creates global dependency container, executes endpoint lookup, middleware (before and after), etc. 
| Response fill             | It fills response with endpoint result. During  response fill content can be processed by Content processing classes.                     |

## Index file

AtomPie does not need you to create index.php file to start your application
just configure you Apache server to AtomPie/System/Public folder where the file is located.

For development purposes you can point you browser to index.php and application will start.
No need to configure virtual hosts inside apache to start working with framework. 
When you finish your development you can configure apache virtual host to point to
index.php file. 

## Custom index file

There are cases when you need to modify index.php file. Then you can 
place it in you project. 

Copy the following content to your index.php file
 
```php
<?php
use AtomPie\Core\Dispatch\DispatchManifest;
use AtomPie\Core\FrameworkConfig;
use AtomPie\System\Context;
use AtomPie\System\Kernel;

$sVendorDir = __DIR__ . '/../../../../vendor/';
/** @noinspection PhpIncludeInspection */
$oLoader = require $sVendorDir . 'autoload.php';

$oConfig = new FrameworkConfig(
    realpath(__DIR__ . '/EndPoint'),  // folder for endpoint declatations
    "Main" // Default endpoint
);

$oDispatchManifest = DispatchManifest::factory($oConfig);
$oContext = new Context($oDispatchManifest->getEndPoint(), $oConfig);

// Kernel

$oKernel = new Kernel($oLoader);
$oResponse = $oKernel->boot($oConfig, $oDispatchManifest, $oContext);
$oResponse->send();
```
 
## Details of index.php
 
Take closer look to the example above. It starts the application and 
configures the framework.

First parameter in FrameworkConfig is the path to folder where declaration of
endpoints will de defined. See Endpoint section for more information on end points.

Second parameter is default endpoint name. It is used 
if you do not type any endpoint name into url this class will be used. 
In the example above default endpoint is defined as Main. 
"Main" is a file name that should be placed in EndPoint folder. 


 
