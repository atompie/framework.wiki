# Bootstrapping

Bootstrapping is the process of starting your application through
framework.

AtomPie does not need you to create index.php file to start your application
just create folder .atompie and save file boot.php into this folder.

Then paste the following code into this file.
 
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
 
 The code returns the closure that will return FrameworkConfig class
 when AtopIe starts. FrameworkConfig class configures how the frameworks
 runs.
 
 The only thing you have to change is the $oEndPointsNamespaces variable
 that defines where the endpoints of your application are located. Just 
 type the namespaces with endpoints and you are ready to go. There may 
 be several namespaces.
 
 Index.php file is located inside framework in vendor folder in AtomPie/System/Public
 folder. You can point you browser to index.php and application will start.
 No need to configure virtual server inside apache.
 
## Details of boot.php
 
 