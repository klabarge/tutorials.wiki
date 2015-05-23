#Setting Up A Raw Printer in Ubuntu Linux

##Background

These steps will allow a USB or Network attached printer to receive raw commands through the Firefox web browser on Ubuntu Linux.

The sample.html provided with jZebra is intended to run from the local file system, however newer Firefox versions may not run the applet unless it is hosted from a web server.  
If you experience issues getting the applet to load, running a [small LAMP server](https://help.ubuntu.com/community/ApacheMySQLPHP) is recommended. This will run a portable web server on your Ubuntu Desktop.  Installing and configuring LAMP is outside the scope of this tutorial.

****

##Steps
1. Visit http://www.javatester.org/version.html to confirm Java is installed and running properly.
 * If Java is not installed, install **OpenJDK Java 7 Runtime** using the **Ubuntu Software Center** (or [click here] (http://apt.ubuntu.com/p/openjdk-7-jre)).

    > **Note:** Oracle Java can be used if necessary, but this process is outside the scope of this tutorial.    More information on versions can be found [here](https://help.ubuntu.com/community/Java).

 * To enable Java in the Firefox web browser, install **Icedtea Java 7 Plugin** using the **Ubuntu Software Center** (or [click here] (http://apt.ubuntu.com/p/icedtea-7-plugin)).

    >**Note:** KDE Desktops may also need "xul-runner" installed.

 * If you are running an older version of Java (1.5, 1.6, etc), it has been reported that older versions of Java need to be removed completely for Java 7 to work properly in Ubuntu as the browser will fall back to the older version.

1. In OpenJDK,, the output normally seen in the Java Console is only visible when the web browser is launched from a terminal window.

   In Ubuntu, open a **new terminal > Firefox > Enter**

    ![image](https://cloud.githubusercontent.com/assets/12505463/7784987/b1c9a760-0149-11e5-9d97-3e39f5fbe732.png)

1. Open **System Settings > Printers**

    ![image](https://cloud.githubusercontent.com/assets/12505463/7784990/d323b306-0149-11e5-99bf-67fbe120a276.png)

1. Click **+Add**



