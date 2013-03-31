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

## PYTHONPATH
`PYTHONPATH` alternatively this variable can be used to locate modules. This is very useful when scripts are run from Eclipse using PyDev.

# Usage
    usage: dump.py [-H|--help] [-V|--verbose] [-I|--ignore-secure-device] 
        [-F|--force-view-server-use] [-S|--do-not-start-view-server]
        [-i|--uniqueId] [-x|--position] [-d|--content-description]
        [-c|--center] [serialno]


## -H | --help
Prints the help message and command line usage

## -V | --verbose
Sets the verbose mode for ViewClient.

## -I | --ignore-secure-device
Ignores that a device is in secured as explained in [secure mode](Secure-mode).

This is useful when used in combination with [LocalViewServer](LocalViewServer).

## -F | --force-view-server-use
Forces the use of *ViewServer* even if the conditions to use *UiAutomator* are present. These conditions are depicted in [Select the correct implementation](wiki#select-the-correct-implementation).
Basically, if the device run on *API 16* or greater it can use *UiAutomator*, but if for some reason you want to still use the previous *ViewServer* method you can force it using this option.

*ViewServer* is much slower than *UiAutomator*, so it seems there are no reasons to use it when the latter is available. However there is one reason that may have some weight and this is the availability of the same View ID's used in the layouts.

## -S | --do-not-start-view-server
Avoids starting the *ViewServer* even when it's not present on the device.

This is useful when used in combination with [LocalViewServer](LocalViewServer).

## -i | --uniqueIds
Dumps unique ID's for all the Views. Sometimes Views have no unique ID's or even no ID's at all. This option generates a unique ID for each View and is printed in the dump.

## -x|--position
Dumps the Views' positions on the screen as (top, left, width, height)

## -d | --content-description
Dumps the content description for each View. *NAF* is printed for Views with no content description.

## -c | --center
Dumps the View center coordinates as (x, y).

## serialno
Specifies the serial number of the device to use if the device serial number cannot be determined automatically for some reason or if there are several devices connected.