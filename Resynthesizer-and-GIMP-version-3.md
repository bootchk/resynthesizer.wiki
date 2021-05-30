The "deprecations" branch (the development branch) is compatible with the future GIMP version 3.

Both GIMP 3 (its 2.99.x releases and its master branch) and the deprecations branch of the Resynthesizer are work in progress.
Do not use them except for testing.

### Changes in the deprecations branch

* Rewrites the control panel plugin in Python and GimpFu, instead of C and Gtk2.  Eliminates compile time dependency on the Gtk2 library.
* Update calls to deprecated libgimp procedures
* Rewrite Python plugins to Python 3
* Use meson build system instead of the GNU automake build system

###  Resynthesizer version 3 and GimpFu

GimpFu will not be supported by the GIMP organization starting with GIMP version 3.  Instead, plugins will need to be written or modified to use GObject introspection.

However, GimpFu might continue to exist, maintained by third parties.  See the repository https://github.com/bootchk/GimpFu-v3.

For Resynthesizer Python plugins, one of the following will occur:
* continue to use GimpFu
* rewrite to use PyGObject introspection
* rewrite in ScriptFu (which does not use introspection)

Currently, the deprecations branch uses the first option, and seems to work fine.
Although rewriting the plugins is an option, for now it seems easier to maintain GimpFu.
And keeping GimpFu around helps other existing GIMP Python plugins.


