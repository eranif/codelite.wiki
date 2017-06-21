This article tells how to compile and install codelite 10 in cent-os 7 from source code.
First of all,download the source of the codelite 10 and extract it anywhere.
For instance, the source code is extracted into a folder named _codelite-10.0_.
Before we start to compile,we need to install the dependencies:

`sudo yum -y install gtk2-devel binutils-devel`

These two are dependencies for wxWidget.
Now compile and install wxWidget form source code downloaded from [https://www.wxwidgets.org/](https://www.wxwidgets.org/).
Extract the source code and enter into it,input command below:

`./configure && make && sudo make install `

This step could take a quite long time.
Once this was done,we would start to install some other dependencies:

`sudo yum install libssh`

`sudo yum install libssh-devel`

Basically,if we have installed those necessary components including some others tools such as the compiler and clang etc,
there would be no more issues that prevent us from compiling and installing the codelite.
Let's enter _codelite-10.0_,and start to compile and install codelite:

`cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release`

`make -j4`

`make install`

Just install the dependency if any error happens which usually caused by other dependency during the _cmake_ step.All we need is some patience to wait till all those works done!
