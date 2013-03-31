# Introduction
`dump.py` is an extremely valuable tool if you are developing tests or scripts based on [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient).

It was created as a simple example to demonstrate [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) features but it became something more than that.
Nevertheless, the intention is to keep it simple enough to be used as an example, so some extra features will be provided by different tools.

As its name indicates, the main function is to _dump_ the content of the screen present on a device or emulator at any given time, but instead of providing it as a _bitmap_ the result of running `dump.py` is the logical representation of the screen as a tree that can be also printed in textual form.

Some time ago, I wrote an article about [visual image comparison in monkeyrunner](http://dtmilano.blogspot.ca/2011/04/monkeyrunner-visual-image-comparison.html), which is also a valid approach for some situations, but the ability to obtain the tree of Views provides a flexibility and effectiveness very difficult to parallel using graphical methods. One of the advantages is the device, screen, resolution and density independence that allows to run the same test on different devices.

Power came at the cost of simplicity and some command line options were added to permit `dump.py` be used in a variety of cases.

# Environment
In order to run `dump.py` and any other [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) script some environment variables should be provided containing the right values that allow the script to find other components.

## PATH
`PATH` should contain the `<android-sdk>/tools` and `<android-sdk>/platform-tools` directories.

In the example above `<android-sdk>` represents the path to your Android SDK installation directory.

## ANDROID_VIEW_CLIENT_HOME
`ANDROID_VIEW_CLIENT_HOME` contains the path to the [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) directory. This is the directory containing `/src`.

For example:

    export ANDROID_VIEW_CLIENT_HOME=/home/user/workspace/AndroidViewClient/AndroidViewClient

# Usage
    usage: dump.py [-H|--help] [-V|--verbose] [-I|--ignore-secure-device] 
        [-F|--force-view-server-use] [-S|--do-not-start-view-server]
        [-i|--uniqueId] [-x|--position] [-d|--content-description]
        [-c|--center] [serialno]

