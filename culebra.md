**Culebra** helps you create **AndroidViewClient** scripts generating a working template that can be
modified to suit more specific needs.

```
                      __    __    __    __
                     /  \  /  \  /  \  /  \ 
____________________/  __\/  __\/  __\/  __\_____________________________
___________________/  /__/  /__/  /__/  /________________________________
                   | / \   / \   / \   / \   \___
                   |/   \_/   \_/   \_/   \    o \ 
                                           \_____/--<
```

@author: diego
@author: Jennifer E. Swofford (ascii art snake)

# Introduction
`culebra` is another extremely valuable tool in [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) toolbox.

Its main use is to generate templates or scripts that can later be adapted to suit the most demanding needs.
It conveys the full power of [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) and python together.

[dump.py](dump.py) is a script that helps obtaining the _dump_ of the content of the screen currently present on a device or emulator. `dump.py` provides the result as a tree of Views representing the logical content of the screen.

In a similar fashion, `culebra` generates a script, the logically represents and verifies the content of the screen, but instead of comparing bitmaps or using character recognition  

Some time ago, I wrote an article about [visual image comparison in monkeyrunner](http://dtmilano.blogspot.ca/2011/04/monkeyrunner-visual-image-comparison.html), which is also a valid approach for some situations, but the ability to obtain the tree of Views provides a flexibility and effectiveness very difficult to parallel using graphical methods. One of the advantages is the device, screen, resolution and density independence that allows to run the same test on different devices.

Power came at the cost of simplicity and some command line options were added to permit `dump.py` be used in a variety of cases.

# Environment
In order to run `dump.py` and any other [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) script some environment variables should be provided containing the right values that allow the script to find other components.

## PATH
`PATH` should contain the `<android-sdk>/tools` and `<android-sdk>/platform-tools` directories.

In the example above `<android-sdk>` represents the path to your Android SDK installation directory.

If `shebang` is used then it should also be in a directory contained in `PATH`.

## ANDROID_VIEW_CLIENT_HOME
`ANDROID_VIEW_CLIENT_HOME` contains the path to the [AndroidViewClient](https://github.com/dtmilano/AndroidViewClient) directory. This is the directory containing `/src`.

For example:

    export ANDROID_VIEW_CLIENT_HOME=/home/user/workspace/AndroidViewClient/AndroidViewClient

## PYTHONPATH
`PYTHONPATH` alternatively this variable can be used to locate modules. This is very useful when scripts are run from Eclipse using PyDev.

# Usage
```
usage: culebra [OPTION]... [serialno]

Options:
  -H, --help                       prints this help                             
  -V, --verbose
  -I, --ignore-secure-device
  -F, --force-view-server-use
  -S, --do-not-start-view-server
  -i, --find-views-by-id=BOOL      whether to use findViewById() in script      
  -t, --find-views-with-text=BOOL  whether to use findViewWithText() in script  
  -d, --find-views-with-content-description=BOOL whether to sue findViewWithContentDescription
  -r, --use-regexps                use regexps in matches                       
  -C, --verbose-comments
  -U, --unit-test                  generates unit test script                   
  -j, --use-jar=BOOL               use jar and appropriate shebang to run script
  -D, --use-dictionary=BOOL        use a dictionary to store the Views found    
  -R, --auto-regexps=LIST          auto regexps (i.e. clock) 
```

## -H | --help
Prints the help message and command line usage

## -V, --verbose
Sets the verbose mode for the script.

## -I, --ignore-secure-device
Ignores that a device is in secured as explained in [secure mode](Secure-mode).

This is useful when used in combination with [LocalViewServer](LocalViewServer).

## -F | --force-view-server-use
Forces the use of *ViewServer* even if the conditions to use *UiAutomator* are present. These conditions are depicted in [Select the correct implementation](wiki#select-the-correct-implementation).
Basically, if the device run on *API 16* or greater it can use *UiAutomator*, but if for some reason you want to still use the previous *ViewServer* method you can force it using this option.

*ViewServer* is much slower than *UiAutomator*, so it seems there are no reasons to use it when the latter is available. However there is one reason that may have some weight and this is the availability of the same View ID's used in the layouts.

## -S, --do-not-start-view-server
Avoids starting the *ViewServer* even when it's not present on the device.

This is useful when used in combination with [LocalViewServer](LocalViewServer).

## -i, --find-views-by-id=BOOL
Whether to use `findViewById()` in the generated script.

## -t, --find-views-with-text=BOOL
Whether to use `findViewByWithText()` in the generated script.

## -d, --find-views-with-content-description=BOOL
Whether to sue `findViewWithContentDescription()` in the generated script.

## -r, --use-regexps
Use regexps in matches. Every time a selection is done it will use a regexp match instead of text.

## -C, --verbose-comments
Generates verbose comments in the script.

## -U, --unit-test
Generates unit test script.

## -j, --use-jar=BOOL
Whether to use the `jar` and appropriate `shebang` to run script.

## -x|--position
Dumps the Views' positions on the screen as (top, left, width, height)

## -D, --use-dictionary=BOOL
Use a dictionary to store the Views found.

## -R, --auto-regexps=LIST
When used in conjunction with `-r` or `--use-regexps` some cases are identified and
the pattern is automatically replaced by pre-existing patterns.
`LIST` is the list of replacements to apply separated by `,`.
The supported pre-existing matches are:
* **clock**
Matches clock values (HH:MM) that may appear in some places like the statusbar.

## serialno
Specifies the serial number of the device to use if the device serial number cannot be determined automatically for some reason or if there are several devices connected.

# Examples

## UiAutomator dumping Views center coordinates (emulator, version 4.2)

This examples uses *UiAutomator* as the API 16 present in the emulator allows it.

[[images/device-2013-03-31-024223.png|width=400px]]

Dumps center coordinates.
Also sets verbose output.

    $ dump.py -Vc

the dump obtained is

```
Connecting to a device with serialno=.* with a timeout of 60 secs...
Connected to device with serialno=.*
/home/user/workspace/AndroidViewClient/AndroidViewClient/src/com/dtmilano/android/viewclient.py:1076: UserWarning: Running on emulator but no serial number was specified then 'emulator-5554' is used
  warnings.warn("Running on emulator but no serial number was specified then 'emulator-5554' is used")
android.widget.FrameLayout id/no_id/1  (400, 608)
   android.widget.LinearLayout id/no_id/2  (400, 608)
      android.widget.FrameLayout id/no_id/3  (400, 624)
         android.widget.FrameLayout id/no_id/4  (400, 624)
            android.widget.TabHost id/no_id/5  (400, 624)
               android.widget.LinearLayout id/no_id/6  (400, 624)
                  android.widget.FrameLayout id/no_id/7  (400, 84)
                     android.widget.TabWidget id/no_id/8  (400, 84)
                        android.widget.TextView id/no_id/9 Apps (47, 84)
                        android.widget.TextView id/no_id/10 Widgets (155, 84)
                  android.widget.FrameLayout id/no_id/11  (400, 670)
                     android.view.View id/no_id/12  (400, 670)
                        android.view.View id/no_id/13  (400, 659)
                           android.view.View id/no_id/14  (400, 669)
                              android.widget.TextView id/no_id/15 --HW Drawing Performance (80, 229)
                              android.widget.TextView id/no_id/16 API Demos (240, 229)
                              android.widget.TextView id/no_id/17 Browser (400, 229)
                              android.widget.TextView id/no_id/18 Calculator (560, 229)
                              android.widget.TextView id/no_id/19 Calendar (720, 229)
                              android.widget.TextView id/no_id/20 Camera (80, 405)
                              android.widget.TextView id/no_id/21 Clock (240, 405)
                              android.widget.TextView id/no_id/22 Custom Locale (400, 405)
                              android.widget.TextView id/no_id/23 Dev Settings (560, 405)
                              android.widget.TextView id/no_id/24 Dev Tools (720, 405)
                              android.widget.TextView id/no_id/25 Downloads (80, 581)
                              android.widget.TextView id/no_id/26 Gallery (240, 581)
                              android.widget.TextView id/no_id/27 Gestures Builder (400, 581)
                              android.widget.TextView id/no_id/28 HW Drawing Performance (560, 581)
                              android.widget.TextView id/no_id/29 Messaging (720, 581)
                              android.widget.TextView id/no_id/30 Music (80, 757)
                              android.widget.TextView id/no_id/31 People (240, 757)
                              android.widget.TextView id/no_id/32 Phone (400, 757)
                              android.widget.TextView id/no_id/33 ResourcesActivity (560, 757)
                              android.widget.TextView id/no_id/34 SampleActivity (720, 757)
                              android.widget.TextView id/no_id/35 Search (80, 933)
                              android.widget.TextView id/no_id/36 Settings (240, 933)
                              android.widget.TextView id/no_id/37 Speech Recorder (400, 933)
                              android.widget.TextView id/no_id/38 Trashcan2Activity (560, 933)
                              android.widget.TextView id/no_id/39 Widget Preview (720, 933)

```

The lines at the beginning are the verbose description of the connection. Because no *serialno* was specified on the command line the regular expression `.*` that matches any device or emulator is used. In this case the only device present is the emulator-5554.

It's not possible to determine the serial number for the emulator and thus the warning tells us that emulator-5554 was assumed.

Following we have the View tree for the emulator in that precise moment.
The class for each View is printed as well as the assigned IDs, the text if any and center's coordinates.