TODO: add detail / directions to this

## Create your own fork of the repo
* On the ASB main repo, click on the "Fork" button at the top right corner

![image](https://user-images.githubusercontent.com/105614059/173252501-7fe92290-2b77-4268-9e81-ce0648bd0cc2.png)
* This should create a repo similar to:  `https://github.com/<your username here>/AirSkyBoat.git`

### Install required tools
* [Git for Windows](https://gitforwindows.org/) - to commit/push/retrieve code from your remote 
* [MariaDB](https://mariadb.org/) - storage for all of the server data
* [Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/community/) - Required for system build
* [Visual Studio Code](https://code.visualstudio.com/) - Excellent coding environment
* [Python](https://www.python.org/downloads/) - **Download the latest version!** Check "Add Python 3.x to PATH". Click on "Customize installation" then everything should be checked on the first window that shows up > Next. Options 2, 3 and 4 should be checked on the second window. Install > Close. Make sure .py files are associated with Python by default so you can double click on them to open them.

### Clone your forked repo to your local machine
* Create a folder on your system to house the code
* Open a git-bash in the base folder:

![image](https://user-images.githubusercontent.com/105614059/173252753-746526e7-f475-435b-b009-5a610bb4f5ca.png)

* In the git bash terminal, enter the following command:  

`git clone --recursive https://github.com/AirSkyBoat/AirSkyBoat`

### Setting up the database

* In the `tools\` folder, right click + holding the Shift key > context menu: Open command window here/Open PowerShell window here.: then type:

`py -3 -m pip install -r requirements.txt`

* This will download and install MySQL Connector Python, gitpython, pyyaml, colorama and pip.  Follow this with:

`py -3 dbtool.py` (or just double click on topaz\tools\dbtool.py)

* In the new dbtool window:

`"Database tpzdb (default name, change it in the .conf files if you want a different one) does not exist. Would you like to create new database: tpzdb? [y/N]" > y > Enter`

