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
1. **Optional:** Uninstall all Java versions
 * If you do not require a specific version of Java for another program, it is highly recommended to uninstall all versions currently installed prior to updating
 * To uninstall, go to Control Panel > Programs  > Programs and Features
1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
 * If on a 64-bit operating system, you may have both 32-bit and 64-bit Java versions installed.  If this is the case, make sure to download and install both versions
 * You can check for 32-bit installations by verifying if there is a Java folder in `C:\Program Files (x86)`
1. Run the installer(s) and follow the prompts on the screen
 * The installer will look similar to `jre-8u91-windows-x64.exe`
 * If you did not follow step 2, you may be prompted to uninstall out-of-date versions of Java.  If you are certain you do not need the older versions, it is recommended to uninstall.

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
1. **Optional:** Uninstall all Java versions
 * If you do not require a specific version of Java for another program, it is highly recommended to uninstall all versions currently installed prior to updating
 * Open a terminal (found in Applications > Utilities) and type the following commands:

  ```
  sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin 
  sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefpane
  ```
1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
1. Run the installer and follow the prompts on the screen
 * The download should look similar to`jre-8u91-macosx-x64.dmg`
1. Verify the Java version
 * System Preferences > Java > About

   > **Note:** If using the terminal `java -version` to detect the Java version, this will fallback on the JDK version found on the system.  It is best to use the above method.

1. Launch QZ Tray
 * If there is no desktop shortcut, go to Applications > QZ Tray

### Linux

1. Make sure QZ Tray and other Java dependent software are closed out of
 * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit

1. Download and install Java

 #### Using the Terminal
 
 AdoptOpenJDK has a PPA for Debian, Rhel, and OpenSUSE flavors of Linux. Below are instructions for Ubuntu. AdoptOpenJDK's documentation for other flavors [can be found here](https://medium.com/adoptopenjdk/adoptopenjdk-rpm-and-deb-files-7003ba38144e).

 Alternatively, you may download and install AdoptOpenJDK11 [directly from AdoptOpenJDK.net](https://adoptopenjdk.net/releases.html)

 ##### Ubuntu
 * Import AdoptOpenJDK's GPG Key
   ```
   wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -
   ```
 * Add the PPA
   ```
   sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
   ```
 * Update the package manager
   ```
   sudo apt-get update
   ```
 * Install AdoptOpenJDK11
   ```
   sudo apt-get install adoptopenjdk-11-hotspot
   ```

 * On the command line

   ```
   java -version
   ```

 * If the wrong version of Java is displayed, you can use this command to switch

   ```
   sudo update-alternatives --config java
   ```

   ![image](https://user-images.githubusercontent.com/12505463/58195690-8a600d00-7c96-11e9-825c-b6c2b21aecba.png)

1. Launch QZ Tray

 If there is no desktop shortcut:
  * Search for "QZ Tray"
  * Go to `usr/share/applications` and find QZ Tray