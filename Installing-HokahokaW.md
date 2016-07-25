[Mathematica packages](http://reference.wolfram.com/workbench/index.jsp?topic=/com.wolfram.eclipse.help/html/tasks/applications/packages.html) are simply a collection of *.m files (more recently, *.wl "Wolfram language" files), usually with a specific, package file specific scope specified. [Mathematica applications](http://reference.wolfram.com/workbench/index.jsp?topic=/com.wolfram.eclipse.help/html/tasks/applications/packages.html) can add documentation and additional helper files (such as Java *.jar programs).

For basic functionality, all that is needed are these *.m/*.wl files. For documentation to function, however, the package must be installed using a Mathematica menu option (described below), which registers the program in the Documentation Center.


# Download package from Github

Download the HokahokaW application from github, using one of the following methods: 

1. (For end users who will not program) Clone the git repository (clone address [https://github.com/ktakagaki/HokahokaW.git](https://github.com/ktakagaki/HokahokaW.git) ), using ```git clone``` or a graphical interface. The ```master``` branch, which will show by default, is the deployment version. This is not the most cutting-edge version, but is packaged with the minimum necessary files/documentation for the application to function.

2. (For users who will program, and may file a pull request a some point) Clone the repository (as described above in 1.), but switch to the ```dev``` branch after cloning. The ```dev``` branch contains metafiles and documentation sources which are necessary for development. This ```dev``` branch is deployed periodically to the ```master``` branch using [Wolfram Workbench](https://www.wolfram.com/products/workbench/).

___## Place packages on Mathematica path___
Once you clone the above packages, you need to place them on the Mathematica system path, so that they can be accessed by the Mathematica kernel. For this, you will edit [one of the ```init.m``` files](http://reference.wolfram.com/language/ref/file/init.m.html), as you did in the first section for the JVM.    

`````Mathematica
AppendTo[$Path,"C:\\prog\\_w\\HokahokaW"];
AppendTo[$Path,"C:\\prog\\_w\\NounouW"];
AppendTo[$Path,"C:\\prog\\_w\\FFmpeg"];
`````
These directories should point to the Git root directory as follows:
(note the backslash escape character ```"\\"```. The package file ```NounouW.m``` will, in this case, be found by Mathematica in the location: ```C:\prog\_w\NounouW\NounouW\NounouW.m```).

![](images/NounouWInstallationDirectory.png)

## Check installation
You can check that installation was successful by opening a new notebook and evaluating the following:

![](images/TestNounouWInstallation.png)


You can check the installation by running the standard ```toString``` function off of the ```NounouW``` accessor static object, which is loaded as ```NN```:
`````Mathematica
In[2]:= NN`toString[]

Out[2]= "Welcome to nounou, a Scala/Java adapter for neurophysiological data.
Last GIT info from file resource: NNGit.gson.txt
  + current HEAD is: 1a58c41332bd336e036338dfedc8b6c19c080f3e
  + current branch is: master
  + remote names are: https://github.com/ktakagaki/nounou.git, 
https://github.com/slentzen/nounou.git, 
https://github.com/dowa4213/nounou.git"
`````