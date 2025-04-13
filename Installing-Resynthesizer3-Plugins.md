# About

These are technical details.
Most users should not care, since an installer app will take care of installation.

This is for version 3 of the Resynthesizer and version 3 of the GIMP application.

# Installing Plugins Manually

Read this section when:
* you built Resynthesizer yourself and want to check the installation,
* or you downloaded the plugins yourself and want to know how to install them.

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

# Technical Specification

The definitive spec is the meson.build files in the repository.
They are formal scripts that define how to install the Resynthesizer plugins.
When the installation process changes, so do the meson.build files.

The Resynthesizer project only supports the Meson build system.
The Meson build system works on all major platforms: Linux, Windows, and MacOS.

The meson.build files install Resynthesizer plugins according to rules that the GIMP project dictates.

# What Plugins are Ready

As of this writing, some (not all) of the Resynthesizer plugins
(that were in version 2) are ready for GIMP version 3.
They are in "beta" state, ready for testing but subject to change.

Work porting them is not complete!
These details may yet change, until we make a tagged release!
In particular, "resynthesizer" might be renamed to "plug-in-resynthesizer3".
Also, more plugins may be ported, some may be dropped, and some may be added.

```
resynthesizer (.exe, the "engine" plugin)
plug-in-resynth-controls.scm (the Filters>Map>Resynthesizer... plugin, the full "control panel")
plug-in-heal-selection.scm
plug-in-heal-transparency.scm
plug-in-heal-map-style.scm
plug-in-heal-render-texture.scm
```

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

Note the Resynthesizer plugins of version 2 were in Python but now they are in Scheme.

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
