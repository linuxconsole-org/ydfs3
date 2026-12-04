# About Ydfs

(Your Distro From Scratch) is a tool to build your own linux distribution 

# About Ydfs 3.0

This new (expermiental) branch is designed to use modern tools such as :

* Systemd (TODO)
* Wayland (TODO)

The release source packages commes from Arch Linux

See at :

> core/packages/list-core-x86_64

> core/scripts/echo-archpkg

> core/packages/build-packages

# Current status

* Just build a lightweight iso running

> make init
> make

# Init

If the archpkg folder is empty, new archpkg files are downloaded to $HOME/ydfs3/archpkg/ 

To keep current state, you have to copy $HOME/ydfs3/archpkg/ in archpkg
