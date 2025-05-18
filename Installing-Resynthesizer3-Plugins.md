# About

These are technical details.
Most users should not care, since a build, or an installer app, will perform installation.

This is for version 3 of the Resynthesizer and version 3 of the GIMP application.

Read this section when:
* you built Resynthesizer yourself and want to check the installation,
* or you downloaded the plugins yourself and want to install them by hand

# Installing Plugins Manually

Starting with version 3 of the Resynthesizer, all plugins are installed:

* to a /plug-ins directory (details vary by platform, by sandboxing, and by "for user" versus "for all users".)
* each to their own sub-directory having the same base name
* marked with permission to execute

For example, on Linux:

```
~/.config/GIMP/3.0/plug-ins/plug-in-heal-selection/plug-in-heal-selection.scm
~/.config/GIMP/3.0/plug-ins/resynthesizer/resynthesizer
```

In the example, note this is for a particular user, installed to their "home" directory.
Each plugin is in a separate subdirectory of /plug-ins.
One plugin has suffix .scm and is a human readable script, but the file has permissions to execute.
The other plugin is a binary, i.e. executable (with suffix .exe on some platforms.)
This is not a complete example!

Again note that the most useful plugin "Heal Selection" cannot be installed by itself,
but requires the installation of the "engine" plugin.

# Technical Specification

The definitive spec is the meson.build files in the repository.
They are formal scripts that define how to install the Resynthesizer plugins.
When the installation process changes, so do the meson.build files.

The meson.build files install Resynthesizer plugins according to rules that the GIMP project dictates.

The meson build system is available on all the major platforms.
The compile step usually works.
The install step *might* work on all platforms,
but usually other build tools, such as MinGW on Windows, and MacPorts on MacOS,
are needed for proper build and installation.

# What Plugins are in Resynthesizer 3

These are the Resynthesizer plugins for GIMP version 3:

```
file name                         GIMP menu item

resynthesizer                    no menu item, an .exe, the "engine" plugin)
plug-in-resynth-controls.scm     Filters>Map>Resynthesizer... , the full "control panel"
plug-in-heal-selection.scm       Filters>Enhance>Heal Selection...
plug-in-heal-transparency.scm    Filters>Enhance>Heal Transparency...
plug-in-uncrop.scm               Filters>Enhance>Uncrop...
plug-in-map-style.scm            Filters>Map>Style...
plug-in-render-texture.scm       Filters>Render>Texture...
plug-in-resynth-fill-pattern.scm Image>Edit>Fill with Pattern Seamless...
```

These plugins from Resynthesizer 2 are obsolete in Resynthesizer 3:
```
Filters>Enhance>Sharpen by Synthesis...
Filters>Enhance>Enlarge and Sharpen by Synthesis...
```
(I dropped them because most people don't use them,
and there are better alternatives.  
They are still in the repo, but need porting.)

# More Information

Refer to [Gimp Developer Site](https://developer.gimp.org/)

In particular, read [about ScriptFu plugins](https://developer.gimp.org/resource/writing-a-plug-in/tutorial-script-fu/)
since most Resynthesizer plugins are ScriptFu (more precisely, in Scheme)
except for the engine plugin in C.

Briefly, ScriptFu plugins from GIMP 2 are called "old style" and are deprecated.
They were installed to /scripts.
Any "new style" Scheme plugins are:
* installed to /plug-ins like plugins in other languages
* are independently interpreted (rather than served by the extension-script-fu process, itself a plugin.)
* have improved GUI, i.e. dialogs

The Resynthesizer plugins of version 2 were in Python but now they are in Scheme.

# Differences From Resynthesizer version 2

Plugins are:
* installed to /plug-ins AND in a subdirectory and marked executable as stated earlier.
* written in Scheme with suffix .scm instead of in Python with suffix .py, except for the engine plugin
* renamed to have prefix "plug-in-" instead of "python-fu-" to meet naming conventions
* are "shebang" scripts having first line: "#!/usr/bin/env gimp-script-fu-interpreter-3.0", except for the engine plugin in C
* the plugin that lets you directly use the engine, the so-called "control panel" plugin,
i.e. Filters>Map>Resynthesizer...
is no longer written in C but is written in Scheme and has a .scm suffix

*As in version 2, the "engine" plugin must be installed for the other plugins to work.*

*Also, the GIMP app must be installed, and the gimp-script-fu-interpreter-3.0, a separate executable from the GIMP app.*
