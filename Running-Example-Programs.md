There is unfortunately a bit to do to get a sample program running besides just building it.

# Permissions

* You must be a member of the `video` group to write to the framebuffer device (i.e. `/dev/fb0`).

        sudo chmod -aG video $USER
        newgrp video # or log out and log back in

* You must be root to remotely manipulate the Linux console (see below).


# Environment Variables

If you have not actually installed the library, but just built from source, you will need to set some
environment variables.

    export BUILD=/path/to/build/directory # obviously, this will be the actual path where you built the code
    export SOURCE=/path/to/source/directory # obviously, this will be the actual path where you checked out the source code

    export GRX_FONT_PATH=$SOURCE/fonts
    export LD_LIBRARY_PATH=$BUILD/src:$BUILD/plugins/video_driver/gtk3
    # if you are using the GObject introspection typelib (e.g. python examples)
    export GI_TYPELIB_PATH=$BUILD/src
    # for debug messages
    export G_MESSAGES_DEBUG=all


# The Linux Console

* These programs only work from the Linux console (aka virtual terminals).
* These are the terminals you access using <key>ALT</key>+<key>CTRL</key>+<key>F1</key>, <key>ALT</key>+<key>CTRL</key>+<key>F2</key>, etc.
* This means they will not work from a remote `ssh` terminal and they will not work
  from a local terminal in a window manager.
* To run programs remotely, use `conspy`:

        # if something like a window manager is running on the display you want to use...
        sudo chvt 6
        # ...should get you a new login prompt. If you have more than one fbdev, then
        # it will depend on `fbcon=map:?` in your kernel command line.

        # then run...
        sudo conspy
        # ... and login

        # now you can run GRX programs...
        LD_LIBRARY_PATH=$BUILD/src $BUILD/example/$PROGRAM


# Working with Small Displays

If you have a small display, it will be hard to read any output of the program
like text messages or error messages using `conspy`. To make it easier, we can
redirect the output to another remote terminal. Open a second terminal and run

    tty

This should return something like `/dev/pts/2`. Now, back in the `conspy` terminal:

    LD_LIBRARY_PATH=$BUILD/src $BUILD/example/$PROGRAM >/dev/pts/2 2>&1

This will redirect `stdout` and `stderr` to the second remote terminal.
