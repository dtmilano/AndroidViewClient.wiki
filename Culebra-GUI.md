Culebra -with its user friendly GUI- is a very powerful tool for generating ready-to-execute scripts for Black box testing purposes.

The GUI has too many features that help testers and developers manipulating their devices or test-agents by just using a (mouse & keyboard) while creating ready-to-execute script in the background and save it as a python file.

It's really beneficial here to mention that, even users with a zero-knowledge in scripting can use the tool to record their test cases as scripted files and re-run them later easily on the test agents. Simply because they don't really need to edit, change or even know what's in those files.

The generated script files are just ready for execution! after recording.

# Usage

Below is a simple way of how to lunch the GUI of the tool. After adb connect the the test agent/device run the following command line in the terminal:

`culebra -UG`

You should see something similar to the following snapshot:

  [[images/culebra-gui.png]]

In case the window is a bit large or larger than the screen then use the scaling option -which is set to 1 by default- to make it fit into your screen. Again from the command line run the following command:

`culebra --scale=0.5 -UG`

Please not that the scaling value can be any number between 0-1. However, from experience a 0.5 scale would be almost perfect for all devices and screen sizes. 

This is basically the very simple way of launching the GUI of Culebra. However, there are a lot of other features available to users to take advantage of that can be displayed by simply typing in Terminal the following:

`culebra --help`

# In-depth Usage 

The main idea of the GUI is to give users (like, testers and developers) the power and flexibility of controlling any android-based device (such as, smartphones, tablets, TVs, etc..) using only a standard mouse and a keyboard. At the same time while controlling the targeted device it generates a python script file that includes every step has been performed by the user. The output file is considered as test case that is ready to be executed from the command line.

All android touch screen gestures that users use on daily basis can be done through this powerful tool