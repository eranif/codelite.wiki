> If you are using Linux, make sure you have installed `xterm` on your machine!

> If you are using Linux, you can customize xterm to function like a modern terminal. Just follow the instructions 
on [[this wiki page|Linux-specificTheXtermDebuggerTerminal]].

First [[Install CodeLite for your OS|http://codelite.org/support.php]]. For this short tutorial, I have installed CodeLite 7.0 on a Windows machine.

* The first time you do this, the *Find Compilers* dialog will pop up. Click OK and continue.

![](http://codelite.org/images/wiki/quick-start/start-1.png)

* Once you've completed the dialogs, click the *Start a new workspace* button.

![](http://codelite.org/images/wiki/quick-start/start-2.png)

* Next, select the type of workspace you want to use (in this example, I chose C++)

![](http://codelite.org/images/wiki/quick-start/start-3.png)

* Click OK and fill in the workspace details

![](http://codelite.org/images/wiki/quick-start/start-4.png)

> Never create a workspace in a folder with spaces in its path

* Right click on the workspace icon and select *Create New Project*

![](http://codelite.org/images/wiki/quick-start/start-5.png)

* The *New Project Wizard* will appear. Select `Console->Simple Executable (g++)` Of course, you can choose another template that fits your need but for this quick start we will use the `Simple Executable` template. Click *Next* and follow the wizard until it finishes.

![](http://codelite.org/images/wiki/quick-start/start-6.png)

![](http://codelite.org/images/wiki/quick-start/start-7.png)

* Select the tool-chain detected on your machine (on my machine GCC 4.8 was found, and this is what I have selected).

![](http://codelite.org/images/wiki/quick-start/start-8.png)

* Click *Finish* and build your project from the main menu: *Build->Build Project*.

![](http://codelite.org/images/wiki/quick-start/start-9.png)

* To run the generated executable, we use the main menu: *Build->Run*.

![](http://codelite.org/images/wiki/quick-start/start-10.png)

That's it.