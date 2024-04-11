When you get this error after downloading and installing application from any source other than those that Apple seems suited on the Mac OS, the application gets an extended attribute "com.apple.Quarantine". This triggers the message: "<application> is damaged and can't be opened. You should move it to the Bin." Remove the attribute and you can launch the application.
This can be done with the following steps:
 - open a console and type:
 - $ xattr -c <path/to/application.app> [This is the home directory of the application]
 - Lauch, smile and enjoy.