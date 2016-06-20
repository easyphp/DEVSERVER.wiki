**EasyPHP Devserver FAQ**

# Unable to load dynamic library '...whatever.dll'
Generally this error means that the library you want to activate requires other libraries (called *dependencies*) that are missing.

The official PHP documentation provide [a list of the most common libraries and the list of their dependencies](http://ca1.php.net/manual/en/install.windows.extensions.php#install.windows.extensions.overview).

So in order to make your library work:

1. you first have to check if the required dependencies are present in any folder of your system. Fortunately, EasyPHP provide most of them in each PHP folder. For example, the CURL library requires the libeay32 and ssleay32 dependencies (libeay32.dll and ssleay32.dll).
2. then you have to make Windows aware of these dependencies by adding the path to the folder that contains them (the PHP folder) to the _Path_ environment variable.
3. finally restart EasyPHP (and not just Apache) in order to take into account the previous changes.
4. [optional] if you were using PHP in a console (PHP-CLI) and the console is still open, you have to close it and open a new one for the same reasons as step 3.
