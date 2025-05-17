

### The "resynthesizer3" branch

The stable version for version 3 or later of the GIMP app.

Maintained. Any development will be here.

Attributes:

    - Builds with meson.
    - Outer plugins are written in Scheme, courtesy itr-tert.
    - No longer depends on Gtk2, since "Control Panel" plugin now written in Scheme
    - The engine plugin in C is essentially unchanged, but that can change.
    - i18n translations not complete or installed yet

### The "master" branch

The stable version for stable GIMP app 2.10.x.
This branch is frozen, with no maintenance.

Builds with automake tools.
Requires python2.

### The "deprecations" branch

An obsolete development branch, used to develop resynthesizer for GIMP 3.

### The "falseColorMatch" branch 

For the feature "return the coords of the best match, without inpainting."
See the Projects tab of the repository, and other pages of this wiki for more information.
This branch is experimental, in development.