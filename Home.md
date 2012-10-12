AndroidViewClient
=================
**AndroidViewClient** is an extension to [monkeyrunner](http://developer.android.com/tools/help/monkeyrunner_concepts.html) that simplifies test script creation providing higher level operations and the ability of obtaining the tree of Views present at any given moment on the device or emulator screen.

Installation
============
**AndroidViewClient** does not require installation to be used. You only need to download the source distribution and set the environment variable `ANDROID_VIEW_CLIENT_HOME` or `PYTHONPATH` to allow the `monkeyrunner` interpreter to find the required modules.

Example
=======
Source
------
    #! /usr/bin/env monkeyrunner
    '''
    Copyright (C) 2012  Diego Torres Milano
    Created on Feb 3, 2012
    
    @author: diego
    '''
    
    
    import re
    import sys
    import os
    
    # This must be imported before MonkeyRunner and MonkeyDevice,
    # otherwise the import fails.
    # PyDev sets PYTHONPATH, use it
    try:
        for p in os.environ['PYTHONPATH'].split(':'):
            if not p in sys.path:
                sys.path.append(p)
    except:
        pass
    
    try:
        sys.path.append(os.path.join(os.environ['ANDROID_VIEW_CLIENT_HOME'], 'src'))
    except:
        pass
    
    from com.dtmilano.android.viewclient import ViewClient
    
    device, serialno = ViewClient.connectToDeviceOrExit()
    ViewClient(device=device, serialno=serialno).traverse(transform=ViewClient.TRAVERSE_CIT)
