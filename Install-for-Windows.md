Here's a step by step to install on Windows without building from source.*

1.   Find your user plugins folder in Gimp.
  a.    Open Gimp and go to Edit > Preferences.
  b.   Scroll down in left pane and click the almost impossible to click dot/+ sign next to Folders, to expand the Folders section.
  c.   Click Plug-ins
  d.   Click the one that starts C:\Users...
  e.   Click the second icon at top-right whose tooltip is "Show file location in the file manager".
  f.   Close Gimp.

2. Download the latest release, the zip file version - on the project main page look for Releases at right.
2a. In the zip file find the PluginScripts folder
2b. Copy all the .py files from this to your plugins folder
2c. You can throw away the zip file now, we don't need anything else in the downloaded zip file.

3. Download a build for Windows of the resynthesizer software
3a. Visit https://www.gimp-forum.net/Thread-Resynthisizer-Heal-Selection-Runtime-Error?pid=12687#pid12687
3b. At the bottom of the discussion are some zip files to download, download the first of the 3.
3c. Open it
3d. Copy the 2 .exe files (resynthesizer.exe and resynthesizer-gui.exe) to that same plugins folder of yours.
3e. Done! You can delete this zip file too.

4. Open Gimp to complete the installation. Heal selection... is now in the Enhance section of the Filters menu.



*To use Resynthesizer in Gimp on Windows, you'll need to either:

Build the code from source - not on the table for most users who don't have a C++ compiler and a thorough knowledge of building C++ code projects.

- or -

Get copies of the .exe files, which are not included in the release files here.

Building from source just is not realistic for most users, thus the steps published here.