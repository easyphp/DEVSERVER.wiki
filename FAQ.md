**EasyPHP Devserver FAQ**

# Unable to load dynamic library '...whatever.dll'
Generally this error means that the library requires other libraries (called *dependencies*) that are missing.

So in order to make your library work, you have one of the following solutions depending of the library:
* put the dependency library file in your PHP _ext/_ folder and activate it through the php.ini file
* add the path to the dependency library file to the _PATH_ Windows environment variables

The choice between these two options depends of the library you want to activate. Refer to the PHP documentation, where you could find [a table that describes some of the extensions available and required additional dlls](http://ca1.php.net/manual/en/install.windows.extensions.php#install.windows.extensions.overview).