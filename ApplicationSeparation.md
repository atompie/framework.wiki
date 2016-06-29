# Application separation

We propose to separate in different folders framework bootstrapping files 
and application classes. 

Alter running 

> php composer.phar create-project --stability=dev --prefer-dist atompie/project

you will get a scaffold for you new project. Notice that there are two folders.
"Application" folder is intended to hold application files. While "Framework"
holds framework bootstrapping. Please do not put any application class into 
Framework folder.