# dmenu - dynamic menu

dmenu is an efficient dynamic menu for X.

## Status

Maintained.

## Main Source

This is a fork of dmenu from the suckless project: http://git.suckless.org/dmenu

## Patches

* `dmenu-border-20230512-0fe460d.diff`
* `dmenu-caseinsensitive-20200523-db6093f.diff`
* `dmenu-center-20250407-b1e217b.diff`
* `dmenu-dmenupadding-20250627-b1e217b.diff`
* `dmenu-fuzzyhighlight-5.3.diff`
* `dmenu-grid-4.9.diff`

## Build & Installation

Edit `config.mk` to match your local setup (dmenu is installed into the `/usr/local` namespace by default).

Afterwards, run the following command to build and install dmenu (as root if necessary):

    make clean install

## Documentation

See the man pages (`dmenu.1`, `stest.1`) for details.
