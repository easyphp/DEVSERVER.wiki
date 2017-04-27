**EasyPHP Devserver FAQ**

# Does Devserver contain virus ?

Of course not! Not convinced ? You can check the test analysis on [Virus Total](https://www.virustotal.com/en/file/85182499c8ddd3696a4dc77d9c4d88d59eec1f650a976a287b263113370e4b98/analysis/1493221133/). 

# System Error : "The program can't start because MSVCR1xx.dll/MSVCP1xx.dll/VCRUNTIME1xx.dll is missing from your computer. Try reinstalling the program to fix this problem"


Those dll are needed for applications built with Microsoft Visual Studio, like PHP and Apache. This error appears when the proper Microsoft Visual C++ Redistributable is not already installed on your system. The redistributable can easily be downloaded and installed (see below).

The VC14 builds require to have the Visual C++ Redistributable for Visual Studio 2015 [x86 or x64](http://www.microsoft.com/en-us/download/details.aspx?id=48145) installed

The VC11 builds require to have the Visual C++ Redistributable for Visual Studio 2012 [x86 or x64](http://www.microsoft.com/en-us/download/details.aspx?id=30679) installed

The VC9 builds require you to have the Visual C++ Redistributable for Visual Studio 2008 SP1 [x86 or x64](http://www.microsoft.com/en-us/download/details.aspx?id=5582) installed


# Unable to load dynamic library '...whatever.dll'
Generally this error means that the library you want to activate requires other libraries (called *dependencies*) that are missing.

The official PHP documentation provide [a list of the most common libraries and the list of their dependencies](http://ca1.php.net/manual/en/install.windows.extensions.php#install.windows.extensions.overview).

So in order to make your library work, you have to:

1. check if the required dependencies are present in any folder of your system. Fortunately, EasyPHP provide most of them in each PHP folder. For example, the CURL library requires the _libeay32_ and _ssleay32_ dependencies (_libeay32.dll_ and _ssleay32.dll_).
2. make Windows aware of these dependencies by adding the path to the folder that contains them (the PHP folder) to the _Path_ environment variable.
3. restart EasyPHP (and not just Apache) in order to take into account step 2.

Note: if you are using PHP in a console (PHP-CLI) and the console is still open, you have to close it and open a new one in order to take into account step 2.
