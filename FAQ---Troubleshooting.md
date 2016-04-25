### QZ Tray will not load
 1. Sometimes custom `JAVA_HOME` environmental variables will prevent QZ Tray from loading.  In windows this can be checked by going to System > Advanced system settings > Environment Variables

 1. Corrupt Java installation may prevent QZ Tray from loading.  A corrupt Java installation is fairly common in Windows, and can be resolved by reinstalling Java. We recommend using a Java [offline installer](https://java.com/en/download/manual.jsp) when reinstalling.

### Cannot find printers

1. Mac

 We have experienced issues on El Capitan where Java is unable to detect printers. Note that is *entirely a Java bug.*

 The current workaround is to:
  * Open System Preferences
  * Printers and Scanners
  * Right Click > Reset Printing System
  * Re-add all printers

 We realize this is not ideal, but have found no another work-around on Mac.

1. Windows

 Although rare, there are scenarios of not being able to list printers, only being able to list one printer, or listing printers takes several minutes to complete.  This is likely caused by a driver conflict between the offending printer driver and the print spooler, resulting in the entire print subsystem to hang.

 The workaround is to remove the offending printer or printer driver.