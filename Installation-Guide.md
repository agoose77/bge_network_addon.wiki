# [Watch The Video](http://youtu.be/tzgw8SeT7R0)

# Download the network component
To install the network addon, you must first install the networking component, hosted on GitHub at https://github.com/agoose77/PyAuthServer

![Network home-page](main_page.JPG)


***

First, navigate to the latest release for the addon from the [releases page] (https://github.com/agoose77/bge_network_addon/releases)
![Latest release entry](release_addon_latest_.png)
Then, follow the link to the "network dependancy"
![Latest release entry](latest.JPG)
For this release, click the `Source code (zip)` button to download a zip file of the latest networking code.

***

Extract the zip file, and navigate to the directory with "network", "bge_game_system", ..., folders.
![Files inside innermost folder](pyauth_files.JPG)

***

**If you have Python installed locally** (outside of Blender), _with the same major and minor version as the Blender Python console and the same architecture (64bit / 32bit)_, then it's easiest to install directly to the site packages. To do so, open a console window and navigate to the same directory as above
![Directory in command prompt](dir_list.JPG)

Run Python with the following command:
`python setup.py install`
Python will then install the required packages.

Finally, ensure your site-packages are in the %PythonPath% directory (environment variable).

***

**If you do not have Python installed**, then you must find the site-packages folder of the Blender Python install (where X.XX is the Blender version, e.g 2.75), 
> X.XX\python\lib\site-packages

and copy the following packages (listed in setup.py) from the download directory
* network
* bge_game_system
* game_system

We can omit the other folders; they're optional.

***
# Download the addon
Now, the addon can be installed. *Download the download the named zip file*, `bge_network_addon-X.X.X` from the latest release that we found earlier
![Latest release entry](addon_release_latest.JPG)
 
 ***
 
 Open a Blender instance, and navigate to the addons panel in the User Preferences window.
 Click the `install from file button`
 ![Install prompt window](install_prompt.JPG)
 
 Select `bge_network_addon-X.X.X.zip` and install it. If this succeeds, the addon will have a checkbox next to it, and can be enabled. 
 If this fails, then a bug report should be [made here](https://github.com/agoose77/bge_network_addon/issues).

***
 
 At this stage, check that the above stages were successful, by launching a Python interpreter (or Blender instance, switching to the Python console window), and executing
`import network`

If this fails, then a bug report should be [made here](https://github.com/agoose77/PyAuthServer/issues).

***