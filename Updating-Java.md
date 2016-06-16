### Compatibility
* :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Objective
Learn the recommended way to install, remove, or upgrade Java

### Steps

1. [Windows](#windows)
1. [Mac OS X](#mac-os-x)
1. [Linux](#linux)

### Windows

1. Make sure QZ Tray and other Java dependent software are closed out of
 * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit
 * Check Windows Task Manager for other Java programs
1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
 * If on a 64-bit operating system, you may have both 32-bit and 64-bit Java versions installed.  If this is the case, make sure to download and install both versions
 * You can check for 32-bit installations by verifying if there is a Java folder in `C:\Program Files (x86)`
1. Run the installer(s) and follow the prompts on the screen
 * The installer will look similar to `jre-8u91-windows-x64.exe`
 * You may be prompted to uninstall out-of-date versions of Java.  If you are certain you do not need the older versions, it is recommended to uninstall.

   ![image](https://cloud.githubusercontent.com/assets/12505463/16134743/fc7a0756-33ec-11e6-8fec-0d82098df0cc.png)

1. Verify the Java version
 * Go to the start menu and search for "Java" > open "Configure Java" > Click "About..."
 * Alternatively, you can open a Command Prompt and type `java -version`

   ![image](https://cloud.githubusercontent.com/assets/12505463/16134934/33555860-33ee-11e6-8902-84cc9f445141.png)

1. Launch QZ Tray
 * If no shortcut has been created, `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\QZ Tray`

### Mac OS X

1. Make sure QZ Tray and other Java dependent software are closed out of
 * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit
1. Uninstall ###FIX ME###

 ```
 sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin 
 sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefpane
 ```
1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
1. Run the installer and follow the prompts on the screen
 * The download should look similar to`jre-8u91-macosx-x64.dmg`
1. Verify the Java version
 * System Preferences > Java > About