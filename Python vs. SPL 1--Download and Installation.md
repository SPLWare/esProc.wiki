Python and esProc SPL are both very good programming languages for analyzing and processing data, and some people may be familiar with only one of them. In order to facilitate you to further understand these two languages and choose a more suitable programming language for yourselves, here we provide a series of articles comparing the advantages and disadvantages of these two languages in various aspects.


Mastering a programming language definitely starts with downloading and installing, so here we'll start by comparing the downloads and installations of Python and esProc SPL.



## Python 

Python installation is a bit of troublesome for non-professionals, and one of the greatest difficulties is package management and different versions of Python, which can be very annoying for spending a morning or even a few days in installing a few packages. Anaconda is not a language, it's just an integrated management tool or system of python, which can save us a lot of unnecessary trouble. It integrates all the packages that python needs to perform relevant data calculation and analysis, so we just need to install the Anaconda software and nothing else, including the python software.


This is probably the most convenient way to install the Python environment and external libraries, so here introduces this method.


### Install Anaconda

The link to download Anaconda is:

<a href="https://www.anaconda.com/download/" rel="nofollow" target="_blank">https://www.anaconda.com/download/</a>


After getting to the page, click the "download" button, select the system and version you want to install, and download it.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430268000113d.png" > 

After downloading, double click to start the installation.


1\. On the "Welcome" page, click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384303480006a57.png">

2\. On the "License Agreement" page, click the "I Agree" button to accept the agreement.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430356000262b.png" > 

3\. On the "Select Installation Type" page, if there is one user, select "Just Me"; if there are multiple users, select "All Users", and click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384303640007b11.png" > 


4\. On the "Choose Installation Location" page, you can select the installation location of Anaconda with "Browse..." button, and then click "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430409000d9df.png" > 


5\. On the "Advanced Installation Options" page, check the second option, and click the "Install" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430417000358f.png" > 


Description:


**Add Anaconda to my PATH environment variable**: Officially, it is not recommended to add Anaconda to the PATH environment variable for fear that it will interfere with other software, but to use Anaconda by opening Anaconda Navigator or Anaconda Prompt from the Start menu ( In fact, it doesn't matter if you check the option or not, you can change the PATH later yourself).


**Register Anaconda3 as my default Python 3.8**: Check this box unless you plan to install and run multiple versions of Anaconda or Python.


6\. On the "Installing" page, wait a few minutes, and click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430426000e81b.png" > 


7\. On the "Anaconda3 **" page, you are recommended to install Pycharm (here is the trial version, and the installation of community free version will be introduced later), click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384304360004f5d.png" > 


8\. On the "Thank you for installing" page, click the "Finish" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/163843044300080bb.png" > 


### Run Python

After the installation of Anaconda is complete, an additional shortcut will appear in the Start menu, which is the six programs of Anaconda.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430452000580c.png" > 

1\. Anaconda Prompt is the cmd window, which opens as follows:

<img src="http://img.raqsoft.com.cn/uploads/1202/16384304650003aad.png" > 


2\. Type Python to launch the Python interpreter

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430473000d64e.png" > 


3\. Verify whether all the required installation packages exist or not. Here pandas and numpy are represented for verifying.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384304810006557.png" > 


4\. Type "pip list" to view all installed packages.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430488000db6a.png" > 

The installation of Anaconda is complete.


### Introduce Jupyter Notebook

Anaconda also comes with Jupyter Notebook, which is a web-based application for interactive computing. It can be used in the whole process of computing: developing, documenting, running code and presenting results. Interested readers can try it out, and it feels good to use.


### Install Pycharm

For Python, you still need an editor to develop large projects. There are many Python editors, so here is an introduction of Pycharm as an example.


The link to download Pycharm is:

<a href="http://www.jetbrains.com/pycharm/download/#section=windows" rel="nofollow" target="_blank">http://www.jetbrains.com/pycharm/download/#section=windows</a>


<img src="http://img.raqsoft.com.cn/uploads/1202/1638430499000d5e7.png" > 

Generally speaking, you can download it by choosing Community (community version, free of charge).


Download and double click to install it.


1\. On the "Welcome" page, click "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430507000a56a.png" > 


2\. On the "Choose Installation Location" page, you can choose the installation location of Psycharm with "Browse..." button, and click "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430515000558c.png" > 


3\. On the "Installation Options" page, check the setup options according to your needs, and click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430522000d588.png" > 


Description:


"create desktop shortcut": select 32-bit for 32-bit systems or 64-bit for 64-bit systems.


"update PATH variable (restart needed)": add launchers dir to the path.


"update context menu": add "open folder as project".


"create associations": double click .py association file to open it with pycharm.


4\. On the "Choose Start Menu Folder" page, choose according to your needs, and click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384305300004f37.png" > 


5\. On the "Installing" page, wait a few minutes, and click the "Next" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/163843053900027da.png" > 

6\. On the "Installation complete" page, choose whether to reboot, and click the "Finish" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384305480002647.png" > 


### Configure Pycharm


1\. Double click the Pycharm icon on your desktop to enter the "License Agreement" page, check the box to agree, and click the "Continue" button.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638430620000722f.jpg" > 

2\. On the "Data Sharing" page, choose whether to send data as your wish.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384310820002189.jpg" > 

3\. On the "Welcome" page, enter Pycharm.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384310910005f28.jpg" > 


### Use Pycharm

1\. Select "New Project", choose the project location and Python environment, and click "Create".

<img src="http://img.raqsoft.com.cn/uploads/1202/16384311120006630.jpg" > 

2\. Choose whether to look up the operation guide according to your own will (the guide is helpful for beginners to start the operation).

<img src="http://img.raqsoft.com.cn/uploads/1202/1638431120000a438.png" > 

3\. Run main.py and print "Hi, PyCharm".

<img src="http://img.raqsoft.com.cn/uploads/1202/16384311290008e5a.png" > 

Python and its environment are installed so far (if you need external libraries other than those built-in Anaconda, you will need the "pip" command to install them).


## esProc SPL


### Install esProc SPL


esProc SPL is also open source freeware and the installation package is available for download at:

<a href="http://c.raqsoft.com/article/1595817756260" rel="nofollow" target="_blank">SPL Download Link</a>


After downloading, run it and click "Next" continuously to complete the installation.


### Use esProc SPL

1\. Click the "New" button in the upper left corner to create a new file.

<img src="http://img.raqsoft.com.cn/uploads/1202/1638431148000efe1.jpg" > 


2\. Run the newly created "p1" file.

<img src="http://img.raqsoft.com.cn/uploads/1202/16384311610007a1b.jpg" > 

At this point, esProc SPL is ready to use.


## Summary 

The installation and configuration of Python require a lot of stuff, and even the installation of Anaconda is a bit complicated, plus the installation and configuration of Pycharm, which overall is still a pain. The process is not a big problem for professional programmers, but it is still a big obstacle for those ordinary people. 


On the contrary, the installation and configuration of esProc SPL are much easier, and the installation is almost foolproof. All you need is to click "Next" from beginning to end to complete the installation. For non-experts, esProc totally beats Python in terms of program installation.



