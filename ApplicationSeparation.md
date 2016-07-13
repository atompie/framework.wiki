# Application separation

We propose to separate framework bootstrapping files and application classes in different folders. 

Alter running 

> php composer.phar create-project --stability=dev --prefer-dist atompie/project

you will get a scaffold for you new project. Notice that there is only src folder.
It is intended to hold application files. Other bootstrapping files are in .atompie folder. 
Please do not put any application class into .atompie folder.

# Index.php file

AtomPie does not need you to create index.php file to start your application. Folder .atompie has file boot.php where you define framework configuration. To understand how it works read [bootstrapping](Bootstrapping) section.