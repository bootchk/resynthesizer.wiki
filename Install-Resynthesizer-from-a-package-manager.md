
This page is subject to frequent change.  This wiki is publicly editable, so if you find corrections, please edit this page.

### The parties involved

The first party is gimp.org, who maintain, build, and distribute the GIMP app, and an "official" set of plugins for GIMP.

A second party is a user.

A third party is a maintainer of a plugin not maintained by the first party, gimp.org.  The Resynthesizer is a third-party plugin. The Resynthesizer plugin is maintained by the maintainers of this repository, but they do not build and distribute the Resynthesizer plugin.  The first party, gimp.org does not maintain or distribute the Resynthesizer plugin.

A fourth party is a "distributor", such as Debian or Canonical (Ubuntu) or another individual.  A fourth party packages, or creates an installer for, certain sets of software, usually including the operating system, the desktop, and applications.

Increasingly, a fourth party may also be a "bundler", who does not package the operating system.  They bundle individual applications with the desktop and other libraries an app depends on.  The notion of "bundling" originates on Mac operating systems.  Bundling systems for Linux include flatpak, snap, and appImage.

## Linux

### Flatpak

The best source is the flatpack version of Resynthesizer.

[Flatpak GIMP](https://flathub.org/apps/details/org.gimp.GIMP)

Steps:
* install flatpak
* install flatpak GIMP
* install flatpak Resynthesizer

The command:

```
flatpak list gimp
```

will list all the GIMP plugins available as flatpaks.

In this case, the first party (gimp.org) maintains the GIMP flatpak, and a fourth party (certain individuals, including the maintainer of the Resynthesizer plugin) maintain the Resynthesizer flatpak.  Both of which are hosted at i.e. downloadable from, the flathub site.


### Official distribution packages

Formerly, some fourth party distributors such as Debian packaged a bundle of third party plugins for GIMP, for example in the package "gimp-plugin-registry".  That package usually included the resynthesizer.

Formerly, some distributions packaged Python 2 for GIMP in a package "gimp-python."

Increasingly, distributors do not package either Python 2 or the resynthesizer plugin, because Python 2 is not supported.

### Other packages

Some fourth party individuals still package GIMP and third-party plugins for GIMP.

### Other bundles

(Unknown whether there functioning bundles of GIMP with the Resynthesizer for snap and appImage.)

## Windows

An archive of the resynthesizer plugin for Windows may be found [here](https://github.com/pixlsus/registry.gimp.org_static/blob/master/registry.gimp.org/files/Resynthesizer_v1.0-i686.zip)

## Mac OSX

(Unknown)

