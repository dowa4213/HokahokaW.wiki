[Mathematica packages](http://reference.wolfram.com/workbench/index.jsp?topic=/com.wolfram.eclipse.help/html/tasks/applications/packages.html) are simply a collection of *.m files (more recently, *.wl "Wolfram language" files), usually with a specific, package file specific scope specified. [Mathematica applications](http://reference.wolfram.com/workbench/index.jsp?topic=/com.wolfram.eclipse.help/html/tasks/applications/packages.html) can add documentation and additional helper files (such as Java *.jar programs).

For basic functionality, all that is needed are these *.m/*.wl files. For documentation to function, however, the package must be installed using a Mathematica menu option (described below), which registers the program in the Documentation Center.


# Download package from Github

Download the HokahokaW application from github, using one of the following methods: 

1. (For end users who will not make changes to the application) Clone the git repository (clone address [https://github.com/ktakagaki/HokahokaW.git](https://github.com/ktakagaki/HokahokaW.git) ), using ```git clone``` or a graphical interface. The ```master``` branch, which will show by default, is the deployment version. This is not the most cutting-edge version, but is packaged with the minimum necessary files/documentation for the application to function.

2. (For users who will make changes to the application, and may file a pull request a some point) Clone the repository (as described above in 1.), but switch to the ```dev``` branch after cloning. The ```dev``` branch contains metafiles and documentation sources which are necessary for development. This ```dev``` branch is deployed periodically to the ```master``` branch using [Wolfram Workbench](https://www.wolfram.com/products/workbench/).

# Install package

Choose File-Install to install the application and register it in the documentation center.

![](images/InstallMenuCommand.png)

The following dialog should appear. Choose "Application" for type of item, and select the source as the directory from the dropdown. Be sure to choose the internal HokahokaW directory, which is nested in the git root directory. This is important because Mathematica will try to find either ```HokahokaW.m``` or ```HokahokaW/Kernel/init.m``` within its path.

![](images/InstallWindow HokahokaW.PNG)

This command simply copies the application into the standard application directory (```FileNameJoin[{$UserBaseDirectory, "Applications"}]```, which on Windows will be something like ```C:\Users\ktakagaki\AppData\Roaming\Mathematica\Applications```), before registering the application in the Documentation Center. Since it is mainly just a copying to an internal directory, this process will need to be repeated each time the application is updated or a new version is pulled from Github.

# Check installation

You can check that installation was successful by opening a new notebook, typing "hokahokaw" (note that the Documentation Center can search case insensitively), clicking on this word, and pressing the ```F1``` key. This should give the a help screen like the following:

![](images/HokahokaWHelpScreen.png)

# Using HokahokaW

Always start your notebooks with an evaluation of ```<<HokahokaW` ```, which will load the HokahokaW functions for use. (This is done automatically for some packages which use HokahokaW, for example, [NounouW](https://github.com/ktakagaki/NounouW) )