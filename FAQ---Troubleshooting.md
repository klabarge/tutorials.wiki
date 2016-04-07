### QZ Tray won't load
 1. Sometimes custom `JAVA_HOME` environmental variables will prevent QZ Tray from loading.  In windows this can be checked by going to System > Advanced system settings > Environment Variables

 1. Corrupt Java installation may prevent QZ Tray from loading.  A corrupt Java installation is fairly common in Windows, and can be resolved by reinstalling Java. We recommend using a Java [offline installer](https://java.com/en/download/manual.jsp) when reinstalling.

### Cannot find printers

1. Mac
 * We have experienced issues on El Capitan where Java is unable to detect printers. Note that is completely ***a Java bug***

* The current work around is to:
 1. Open System Preferences
 1. Printers and Scanners
 1. Right Click
 1. Reset Printing System
 1. Re-add all printers

We realize this is horrible, but we have not found another work-around.