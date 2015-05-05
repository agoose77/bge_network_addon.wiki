# Download the network component
To install the network addon, you must first install the networking component, hosted on GitHub at https://github.com/agoose77/PyAuthServer

![Network home-page](main_page.JPG)

***
Find the [releases page](https://github.com/agoose77/PyAuthServer/releases),
![Header bar](header.JPG)

and click the `Source code (zip)` button to download a zip file of the latest networking code.
![Latest release entry](latest.JPG)

***

Extract the zip file, and navigate to the directory with "network", "bge_game_system", ..., folders.
![Files inside innermost folder](pyauth_files.JPG)

***

**If you have Python installed locally** (outside of Blender), then it's easiest to install directly to the site packages. To do so, open a console window and navigate to the same directory as above
![Directory in command prompt](dir_list.JPG)

Run Python with the following command:
`python setup.py install`
Python will then install the required packages.

***

**If you do not have Python installed**, then you must find the site-packages folder of the Blender Python install, 
> 2.74\python\lib\site-packages

and copy the following packages (listed in setup.py) from the download directory
* network
* bge_game_system
* game_system

We can omit the other folders; they're optional.

***
# Download the addon
Now, the addon can be installed. At this stage, check that the above stages were successful, by launching a Python interpreter (or Blender instance, switching to the Python console window), and executing
`import network`

If this fails, then a bug report should be [made here](https://github.com/agoose77/PyAuthServer/issues).

***

Following the same steps as above, download the latest release for the addon from the [releases page] (https://github.com/agoose77/bge_network_addon/releases), but *you must download the named zip file*, `bge_network_addon-vX.X.X`
![Download releases page](addon_download.JPG)

Rename the downloaded zip to a new name without the version number
![Rename downloaded zip](rename.JPG)

Open a Blender instance, and navigate to the addons panel in the User Preferences window.
Click the `install from file button`
![Install prompt window](install_prompt.JPG)

Select the bge_network_addon_(...).zip and install it. If this succeeds, the addon will have a checkbox next to it, and can be enabled. 
If this fails, then a bug report should be [made here](https://github.com/agoose77/bge_network_addon/issues).