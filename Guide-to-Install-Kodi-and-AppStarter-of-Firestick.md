**Install Kodi on Fire TV (Stick)**

Step 1: Download Kodi for Amazon Fire TV

Go to the [kodi download apk](https://www.androidapksbox.com/kodi/) page and download the latest apk for Android [ARM version](https://en.wikipedia.org/wiki/ARM_architecture).

Step 2: Put ADB Debugging on your Amazon Fire TV

In order to begin, you should turn on ADB Debugging on your Fire TV. This makes it possible to customize things on your Fire TV stick.

Go to Settings> System> Developer Options> ADB Debugging> ON

Step 3: Find your Fire TV's IP address

Go to Settings> About> Network and enter your Fire TV's IP address. In my case it was 192.168.1.187.

Step 4: Download Fire TV Sideloading ToolKit

There are two tools that can put apps on an Amazon Fire TV. This is the Amazon Fire TV Utility App and the adbFire app. I prefer to use the adbFire app.

Download adbFire and extract the file.

Step 5: Create a Fire TV Device Profile in the adbFire App

Now go to the adbFire folder and open adbFire.exe. Because this is the first time you use adbFire, there will be no devices under "Current Device." Click New to create a new Fire TV device profile.

* Name your profile
* Enter the IP address of your Fire TV (same as Step 3)
* Now create a folder somewhere on your computer. Here are all the details of your Fire TV stored. Browse through the app to the created folder.
* When done, click Save now.

Step 6: Connect now

Now you can install Kodi on your Amazon Fire TV. Select your created profile under "Current Device" and click "Connect"

Step 8: Install Kodi on Fire TV with adbFire

To install Kodi on your Fire TV Stick, you now need to install Install APK and then navigate to the Kodi.app (ARM) file you downloaded in step 1.

Once Kodi is installed on your Fire TV, you will see an Installed message.

**Startup Kodi**

**Install AppStarter**

* Enable "ADB Debugging" and "Apps from Unknown Sources" in Developer Options
* Install "ES File Explorer" from Amazon App Store (search for "Es File")
* Add a Favorite in "ES File Explorer" which "Path" is set to http://fs.bpx.li and "Name" is set to fire
* Open the Favorite to download a .zip-file containing AppStarter
* Open the .zip-file and select the AppStarter APK file for installation
* Follow the installation routine and open AppStarter
* If you want also install Kodi, go to "Updates"-section in AppStarter and select "Update to latest Version" for Kodi

Now presses the Select and Play button for 5 seconds. Your Amazon Fire TV will reboot. Unfortunately, the Fire TV does not place homescreen icons of sideloaded applications. To access Kodi, go to Settings> Applications> Manage All Install Applications> Scroll down and select Kodi> Now press Launch Application.