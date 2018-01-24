GDriveFS is an innovative FUSE wrapper for Google Drive.

**Latest Changes**

Though you can still use the previous authorization flow, there is now a very simple authorization flow that may be used instead by using the 'auth_automatic' subcommand on the 'gdfstool'. Whe you run this command, the browser will automatically be opened, you may or may not be prompted for authorization by Google, a redirection will occur, and we will then automatically record the authorization code. GDFS will temporarily open a small webserver on a random port in order to receive the response. This effectively makes authorization a one-step process for the user. See below for more details.
There is now a default file-path for the credentials ("auth storage file"). Just use "default" and "$HOME/.gdfs/creds" will be the file-path used. See below for more details.
The 'auth' subcommand on the 'gdfstool' command is now obsolete. Though you may continue to use this subcommand, please start using the 'auth_get_url' and 'auth_write' subcommands as this subcommand will be removed in the future.

**Important**

Both PyPI and the Google Code downloads for google_api_python_client have an old version of their libraries, prior to when they fixed some Unicode problems that might cause failure when dealing with downloads/uploads of certain types of files.

To install using git, do the following:

$ git clone https://github.com/google/google-api-python-client

$ cd google-api-python-client
$ sudo python setup.py install
$ sudo python setup.py install_egg_info

**Installation**

In order to install his, we're going to use PIP (to access PyPI). Under Ubuntu, this is done via:

$ sudo apt-get install python-pip

You'll also need to equip your system to perform builds in order to install some of the dependencies. Under Ubuntu, this is done via:

$ sudo apt-get install build-essential python-dev

Now, to install GDriveFS:

$ sudo pip install gdrivefs

**Dependencies**

The versions of a couple of dependencies are relaxed during a normal installation. These dependencies are listed in gdrivefs/resources/requirements.txt. However, there is a concise listing of dependencies and their versions in gdrivefs/resources/requirements_freeze.txt. If you encounter any unexplainable phenomena that might be explained by dependency issues, the solution might be to do a "pip install -U -r <filepath>" using this alternate set of requirements.

**Usage Overview**

Before you can mount the account, you must authorize GDriveFS to access it. GDriveFS works by producing a URL that you must visit in a browser. Google will ask for your log-in information and authorization, and then give you an authorization code. You then pass this code back to the GDriveFS utility along with a file-path of where you want it to store the authorization information ("auth storage file" or "credentials file"). Then, you can mount it whenever you'd like.

Since this is FUSE, you must be running as root to mount.

**Credentials File**

Also referred to as the "auth storage" file.

In previous versions, you were required to provide a file-path to write and read the authorization code to. There is now a default ($HOME/.gdfs/creds). Just literally use the string "default" whereever the credentials file-path is required in order to use this default file-path.

**Automatic Authorization Flow**

There is now a simplified flow that will automatically open the system Web browser, do any authentication necessary, and automatically write the authorization-code to disk:

$ gdfstool auth_automatic

Authorization code recorded.

$ gdfs default /mnt/gdrivefs

This automatic flow will require GDFS to temporarily start a small, internal webserver on the first available port.

**Manual Authorization Flow**

If you need to manually get the URL, browse to it, get the authorization code, and then call the 'auth_write' subcommand to store it:

To get an authorization URL:


$ gdfstool auth_get_url

To authorize FUSE to use your Google Drive account, visit the following URL to produce an authorization code:

https://accounts.google.com/o/oauth2/auth?scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive.file&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=626378760250.apps.googleusercontent.com&access_type=offline


To set the authorization-code, you must also provide the auth-storage file that you would like to save it as. The name and location of this file is arbitrary:

$ gdfstool auth_write "4/WUsOa-Sm2RhgQtf9_NFAMMbRC.cj4LQYdXfshQV0ieZDAqA-C7ecwI"

Authorization code recorded.

Mounting

Once you're ready to mount:

$ gdfs -o allow_other default /mnt/gdrivefs
Or, if you would like to register it in /etc/fstab:

$ ln -s `which gdfs` /sbin/mount.gdfs
$ echo "default /mnt/gdrivefs gdfs allow_other 0 0" >> /etc/fstab
$ mount /mnt/gdrivefs

**Optimization**

By default, FUSE uses a very conservative block-size. On systems that support it, you may elect to use the "big_writes" option. This may dramatically increase the block-size (which improves the speed of transfers). There doesn't appear to be any authoritative documentation as to what systems support it or what the improvements might be, but, so far, it seems like Linux supports it, OSX doesn't, and FUSE will go from using 4K blocks to using 64K blocks.

To use this, pass "big_writes" in the "-o" option-string:

$ sudo gdfs -o big_writes /home/user/.gdfs/creds /mnt/gdrivefs


