# Bootstrapping

Bootstrapping is the process of starting your application through
framework.

It consists of the following steps:

| Step name                  | Description                                    |
|:---------------------------|:-----------------------------------------------|
|Enviroment setup           | Set-ups environment variables. Enviroment class is constructed. It consists of Request, Response, Session, EnvVariables, etc.           |
|Dispatch manifest creation | Creates a class that describes where the request should be dispatched. It splits the request into endpoint class and endpoint method. Dispatch mainfest consist of EndPoinSpec and EventSpec.                                      |
| Dispatch                  | It dispatches request to the endpoint. During dispatch it creates global dependency container, executes endpoint lookup, middleware (before and after), etc. 
| Response fill             | It fills response with endpoint result. During  response fill content can be processed by Content processing classes.                     |

## Index file

AtomPie does not need you to create index.php file to start your application
just create folder .atompie and save file boot.php into this folder.

Index.php file is located inside framework in vendor folder in AtomPie/System/Public
folder. You can point you browser to index.php and application will start.
No need to configure virtual hosts inside apache to start working with framework. 
When you'll finish your development you can configure apache virtual host to point to
index.php file. 

## Boot file

File boot.php should return closure that returns FrameworkConfig when executed.
In order to set up FrameworkConfig class certain values should be passed 
in its constructor.

In order to start quickly paste the following code into .atompie/boot.php file.
 
```php
<?php
 use AtomPie\Core\Config\ConfigSwitcher;
 use AtomPie\Core\FrameworkConfig;
 use AtomPie\File\FileProcessorProvider;
 use AtomPie\Gui\Component\ComponentProcessorProvider;
 use AtomPie\System\EndPointConfig;
 use AtomPie\System\Kernel;
 use AtomPie\System\Namespaces;
 use AtomPie\Web\Environment;
 use Example\Config\Application\Production;
 
 return function(Environment $oEnvironment, Kernel $oKernel) {
 
     /*
      * Local config
      */
     function config() {
         return is_file(__DIR__.'/.config')
             ? file_get_contents(__DIR__.'/.config')
             : null;
     }
 
     /*
      * Catch kernel events
      */
     $oKernel->handleEvent(Kernel::EVENT_APPLICATION_BOOT, function () {
         // register event handlers
     });
 
     /*
      * EndPoint namespaces 
      */
     $oEndPointsNamespaces = new Namespaces([
         'Example\EndPoint'
     ]);
 
     /*
      * Return framework config
      */
     return new FrameworkConfig(
         "Hello"
         , new EndPointConfig($oEndPointsNamespaces)
         , new ConfigSwitcher(Production::class, config())
         , $oEnvironment
         , [ // Contract fillers
         ]
         , [ // Middleware 
         ]
         , [ // Content processors
         ]
     );
 };
```
 
 The only thing you have to change is the $oEndPointsNamespaces variable
 that defines the location of endpoints in your application. Just 
 type the namespaces of the endpoints and you are ready to go. There may 
 be several namespaces.
 
## Details of boot.php
 
Take closer look to the example above. It returns anonymous function 
with two parameters: $oEnvironment and $oKernel.

```php
return function(Environment $oEnvironment, Kernel $oKernel) 
```

Use those parameters to access environment variables such as config, session, etc.
Use kernel to handle events that are raised during application start.

The closure returns FrameworkConfig, which defines framework behaviour.

```php

     /*
      * EndPoint namespaces 
      */
     $oEndPointsNamespaces = new Namespaces([
         'Example\EndPoint',
         'Example\Endpoint\v1'
     ]);

     /*
      * Return framework config
      */
     return new FrameworkConfig(
         "Hello"
         , new EndPointConfig($oEndPointsNamespaces)
         , new ConfigSwitcher(ProductionConfig::class, config())
         , $oEnvironment
         , [ // Contract fillers
         ]
         , [ // Middleware 
         ]
         , [ // Content processors
         ]
     );
```


First parameter in FrameworkConfig is default endpoint name. it is used 
if you do not type any endpoint name into url this class will be used. 
In the example above default endpoint class is defined as Hello. 
"Hello" is a class name without namespace. 

Second parameter is default endpoint namespaces. This is a set of namespaces 
that will be checked during endpoint lookup. Endpoint look up is a part of 
framework booting. The order of the namespaces has some meaning. The first 
namespace is always checked firsts. If there is a class in that namespace
the rest of the namespaces will be omitted. In the example above framework 
is going to look for class Example\EndPoint\Hello and if id does not exist 
it will look for Example\EndPoint\v1\Hello. If it sill does not exist it will
throw an Exception with message:

Third parameter is ConfigSwitcher. In a multi developer environments where
several developers may work on the same project there is a need to switch
configuration files. Every developer may need its own config file. 
In order to do so you have to tell the how to switch configs.
To do so pass ConfigSwitcher class with two parameters. First is a default
config class name. It will be included if no developer specific class is
defined. Second is a developer specific class name (local config class name). 
In the example above the second parameter depends on the file **.config** where
you provide the local config class name. So if you define file .config with
the name of the local class it will replace global config with provided class.
Remember to igonre .config file while committing to global repository as it
is your local environment configuration.

```php
/*
 * Local config
 */
 function config() {
      return is_file(__DIR__.'/.config')
             ? file_get_contents(__DIR__.'/.config')
             : null;
 }
 
 // then use config function in ConfigSwitcher.
 new ConfigSwitcher(ProductionConfig::class, config());
```

You can define any rule for config switching. Some people prefer to 
set-up local configuration in environment variables.

If you are developing alone you may not need config switching so jues pass
you global configuration and skip second parameter.

```php
 new ConfigSwitcher(ProductionConfig::class);
```

To understand how the config file is build go to [Application Configuration](ApplicationConfig) section.

Fourth parameter is environment variable. Just pass it to Framework config.
 
Fifth parameter is array of contract fillers. This parameter regards [dependency injection](DependencyInjection).
Please read more about contract fillers in [dependency injection](DependencyInjection).

Sixth parameter regards middleware implementation.
 
Seventh parameter is a set of content fillers. It is not used if you use AtomPie as
micro-framework. However if you intend to extend its functionality to handle GUI
requests you may need to pass content processors here. An example of content processor
is a class that handles requests that download files. In order to do that EndPoint can
return File class that is picked by content processor and instead of returning json 
serialized object it interprets it and returns file content. 



 
