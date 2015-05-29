#Getting Started

This is a tutorial for web developers to add a web applet to your page capable of sending raw commands to your printer.  This is common for Barcodes, Thermal Printing, Point-Of-Sales (POS), and other commercial/industry purposes.

This is possible by using JavaScript to talk to Java through the "Applet" interface that is provided by all major web browsers.

##Preliminary Steps

This tutorial assumes you have already successfully completed the following tasks:

1. **qz-print is installed / extracted and is working properly in the web browser.  If this is not the case, please navigate to one of the following and install qz print.**

   * [Free Version](http://www.qzindustries.com/download)
   * [Premium Version](http://www.qzindustries.com/BuyNow)

  If you are having trouble getting qz-print to load properly, follow the tutorial below:

   > **Note:** If you have QZ Tray installed, you _do NOT_ need to follow these instructions.  QZ Tray "just works."

   * [How to Import Certificates into Java](https://github.com/klabarge/hello-world/wiki/Importing-Certificates-into-Java)

1. **Your printer is connected as a raw print queue on your workstation with the name "zebra" (this can be changed later).  Click on the appropriate link below for instructions.**

   * [Setting Up a Raw Printer in Windows](https://github.com/klabarge/qz-tutorials/wiki/Setting-Up-A-Raw-Printer-in-Windows)
   * [Setting Up a Raw Printer in OSX](https://github.com/klabarge/qz-tutorials/wiki/Setting-Up-A-Raw-Printer-in-OSX)
   * [Setting Up a Raw Printer in Ubuntu Linux](https://github.com/klabarge/qz-tutorials/wiki/Setting-Up-A-Raw-Printer-in-Ubuntu-Linux)


When these two steps have been completed, please move on to the next part of this tutorial ([The Code](#the-code)) or use the Index below to navigate to a specific function.

##Index
  * [Finding a Printer](#finding-the-printer)
  * [Sending Raw Commands (Java / php)](#sending-raw-commands-to-the-printer-in-javascript-and-php-raw-printing)
  * [Base64 Printing](#base64-printing)
  * [Epson/Citizen ESC/P Printing](##epsoncitizen-escp-printing)

***

##The Code

If Java is installed and working properly with the browser, the page display should be gray and _not_ yellow (as shown below).  We are now ready to dive into the code behind qz print.

![image](https://cloud.githubusercontent.com/assets/12505463/7827562/dc6398fa-03f6-11e5-85f1-2e46de0cd8f8.png)

We will be looking at the ``sample.html`` file provided with the qz-print download.  This file provides many sample buttons and features.

### Finding the printer
qz-print's parameters are set through JavaScript commands.

1. Insert (or modify) the JavaScript code to search for a printer named "zebra".  The printer name can be anything you wish (ie. "Epson", "Citizen", "Generic", "BOCA", etc.).

    ``` 
      <script>
	function findPrinter(name) {
		// Get printer name from input box
		var p = document.getElementById('printer');
		if (name) {
			p.value = name;
		}
		
		if (isLoaded()) {
			// Searches for locally installed printer with specified name
			qz.findPrinter(p.value);
			
			// Automatically gets called when "qz.findPrinter()" is finished.
			window['qzDoneFinding'] = function() {
				var p = document.getElementById('printer');
				var printer = qz.getPrinter();
				
				// Alert the printer name to user
				alert(printer !== null ? 'Printer found: "' + printer + 
					'" after searching for "' + p.value + '"' : 'Printer "' + 
					p.value + '" not found.');
				
				// Remove reference to this function
				window['qzDoneFinding'] = null;
			};
      </script>
    ```
    * See also `sample.html` section `findPrinter()`

     > **Note:** To select another printer, you can also choose it by index using `applet.setPrinter(index);`

1. Use html code for a **Detect Printer** button using standard HTML input button.  This button has already been provided in `sample.html`.

 ```
 <input type=button onClick="detectPrinter()" value="Detect Printer"><br><br>
 ```

1. To test the **Find Printer** button do the following:
  * Load page in web browser and click **"Find Printer"**
  * View Java console for output. Look for "INFO: Printer found..."

    In the image below, "XPS" was searched and successfully detected by the script.

     ![image](https://cloud.githubusercontent.com/assets/12505463/7828598/803863a0-0403-11e5-8c79-fce9284beb70.png)

 **Java Console Output:**

    ```
     CacheEntry[file:/C:/Users/Kyle/Desktop/qz/qz-print/dist/qz-print_jnlp.jnlp]: updateAvailable=false,lastModified=Thu Aug 07 14:17:14 EDT 2014,length=1938
CacheEntry[file:/C:/Users/Kyle/Desktop/qz/qz-print/dist/qz-print.jar]: updateAvailable=false,lastModified=Thu Aug 07 14:17:13 EDT 2014,length=111770
May 27, 2015 12:20:42 AM qz.LogIt log
INFO: QZ-PRINT 1.8.7
May 27, 2015 12:20:42 AM qz.LogIt log
INFO: ===== JAVASCRIPT LISTENER THREAD STARTED =====
May 27, 2015 12:20:42 AM qz.LogIt log
INFO: Successfully called JavaScript function
    setTimeout(qzReady(), 0)
May 27, 2015 12:21:02 AM qz.LogIt log
INFO: ===== SEARCHING FOR PRINTER =====
May 27, 2015 12:21:03 AM qz.LogIt log
INFO: Found 8 attached printers.
May 27, 2015 12:21:03 AM qz.LogIt log
INFO: Printer specified: \Qxps\E
May 27, 2015 12:21:03 AM qz.LogIt log
INFO: Printer name match: Microsoft XPS Document Writer
May 27, 2015 12:21:03 AM qz.LogIt log
INFO: Using best match: Microsoft XPS Document Writer
May 27, 2015 12:21:03 AM qz.LogIt log
INFO: Successfully called JavaScript function
    setTimeout(qzDoneFinding(), 0)
```

***

### Sending Raw Commands to the Printer in JavaScript and php (Raw Printing)

1. **JavaScript**

   1. Insert (or modify) this JavaScript code to send commands to the printer.  This button has already been provided in `sample.html`
      ```
      function print() {
        // Send characters/raw commands to applet using "append"
        // Hint:  Carriage Return = \r, New Line = \n, Escape Double Quotes= \"
        qz.append("A37,503,0,1,2,3,N,QZ-PRINT TEST PRINT\n");

        // Send characters/raw commands to printer
        qz.print();
       }
      ```
  _See also sample.html section_ `print()`.

    > **Note:** The raw commands provided in the sample are not intended for use with your printer, they're provided as an example.

   1. Add HTML code for a **Print** button.  This button has already been provided in `sample.html`.
      ```
        <input type=button onClick="print()" value="Print"><br><br>
      ```
   1. Test `print.html`
      * Load page in web browser and click **"Find Printer"** button.
      * Click **"Print"** button.

1. **php Printing**

  1. If you would rather use php, replace print() function with this code:
  
   ```
            function print() {
         // Uses the php `"echo"` function in conjunction with qz-print `"append"` function
         // This assumes you have already assigned a value to `"$commands"` with php
         qz.append(<?php echo $commands; ?>);

         // Send characters/raw commands to printer
         qz.print();
      }
   ```

***

###Base64 printing

With this function, you can send base64 encoded characters/raw commands to qz using "append64".  This will automatically convert provided base64 encoded text into text/ascii/bytes, etc.

   ```
       function print() {
       qz.append64("SEVMTE8hICBZT1UgQVJFIFJFQURJTkcgQSBERUNPREVE");
       qz.append64("IEJBU0U2NCBNRVNTQUdFIFNFTlQgRlJPTSBKWkVCUkEu");

       // Send characters/raw commands to printer
       qz.print();
      }
   ```

***

###Epson/Citizen ESC/P Printing

1. Optional CHR() function for easier reading.

  ```
    function chr(i) {
           return String.fromCharCode(i);
    }
  ```

1. Open cash drawer (usually connected to printer via cable).

  ```
    function openCashDrawer() {
           qz.append(chr(27) + "\x70" + "\x30" + chr(25) + chr(25) + "\r");
           qz.print();
     }
  ```

1. Cut paper.

  ```
   function cutPaper() {
          qz.append(chr(27) + chr(105));       // cut paper
   }
  ```

1. Basic font styling.

 ```
    function boldAndCenter() {
         qz.append(chr(27) + chr(69) + "\r");  // bold on
         qz.append(chr(27) + "\x61" + "\x31"); // center justify
     }
 ```

***

###Advanced Print Spooling

Since version 1.0.6, qz-print has the ability to control spooling to the printer. This feature allows to print in batches of 5, 10, etc. This has advantages due to buffer limitation on certain printer models where submitting 100+ labels randomly stop in the middle of printing. In addition, some programmers have had success with using it for easier reprints.

   ```
    function print() {

       // Mark the end of a label, in this case  P1 plus a newline character
       // qz-printknows to look for this and treat this as the end of a "page"
       // for better control of larger spooled jobs (i.e. 50+ labels)
       qz.setEndOfDocument("P1\n");
           
       // The amount of labels to spool to the printer at a time. When
       // qz-print counts this many `EndOfDocument`'s, a new print job will 
       // automatically be spooled to the printer and counting will start
       // over.
       qz.setDocumentsPerSpool("10");      

       // Send characters/raw commands to printer
       qz.print();
    }
   ```

***

###Printing Special Characters

If special ascii, chr, hex or escape characters need to be printed, use the char code, or the "\x" notation. Note, the "NUL" character, or "\x00" is not supported in JavaScript, so appendHex() is needed.

 ```
  function print() {
     // Appends CHR(27) + CHR(29) using `"fromCharCode"` function
     qz.append(String.fromCharCode(27) + String.fromCharCode(29));

     // Appends hexadecimal data
     qz.appendHex("x00x01x02xFF");

     // Send characters/raw commands to printer
     qz.print();
      }
 ```

***

 ```
   // Force special DOS/Win characters on UNIX/Linux
   qz.setEncoding("cp866");       // or
   qz.setEncoding("cp1252");

   // Force UTF8 characters on Windows

   qz.setEncoding("UTF-8");

   // Force MS/DOS Western Europe  (i.e. "Maçã")
   qz.setEncoding("850");

 ```

***

```
 // Submitted via Simon on mailing list jzebra-users@googlegroups.com
 // Print GBP '£' sign using ESC/P
 // First change code page to UK
 qz.appendHex("x1Bx52x03");
 // Then just use '#' where you want your E
 qz.append("#5.00");
```

***

###Advanced Print Spooling 

Since version 1.0.6, qz-print has the ability to control spooling to the printer. This feature allows to print in batches of 5, 10, etc. This has advantages due to buffer limitation on certain printer models where submitting 100+ labels randomly stop in the middle of printing. In addition, some programmers have had success with using it for easier reprints.

```
 function print() {

    // Mark the end of a label, in this case  P1 plus a newline character
    // qz-printknows to look for this and treat this as the end of a "page"
    // for better control of larger spooled jobs (i.e. 50+ labels)
    qz.setEndOfDocument("P1\n");
           
    // The amount of labels to spool to the printer at a time. When
    // qz-print counts this many `EndOfDocument`'s, a new print job will 
    // automatically be spooled to the printer and counting will start
    // over.
    qz.setDocumentsPerSpool("10");      

    // Send characters/raw commands to printer
    qz.print();
  }
```

***

###File Printing

This feature allows a raw file to be spooled directly to the printer.

```
 function printFile() {
         if (qz != null) {
            // Using qz-print's "appendFile()" function, a file containg your raw EPL/ZPL
            // can be sent directly to the printer
            // Example: 
            //     qz.appendFile("http://yoursite/zpllabel.txt"); // ...etc
            qz.appendFile(window.location.href + "/../zpl.txt");
            qz.print();
         }
   }
```

***

###XML Printing

Since version 1.0.8, qz-print has the ability to read the contents of an XML file containing Base64 encoded commands and send these commands to the printer. The function requires two parameters, the URL of the XML file and the tagname containing the Base64 encoded text.

```
   function printXML() {
      // Appends the contents of an XML file from a SOAP response, etc.
      // a valid relative URL or a valid complete URL is required for the XML
      // file.  The second parameter must be a valid XML tag/node containing
      // base64 encoded data, i.e. <node_1>aGVsbG8gd29ybGQ=</node_1>
      // Example:
      //     qz.appendXML("http://yoursite.com/zpl.xml", "node_1");
      qz.appendXML("C:\\zpl.xml", "v7:Image");

      // Send characters/raw commands to printer
      qz.print();
   }
```

***

###Print to File

Since version 1.1.9, qz-print allows printing to a physical file. This is useful for bypassing printer drivers completely and sending raw data to a remote Windows Print Server queue, i.e. \\server\printer. (Thanks André T)

```
  function printToFile() {
    // Append some data
    qz.append("A37,503,0,1,2,3,N,ABC WIDGET CO\n");

    // Note, the doubly escaped forward slashes!
    qz.printToFile("\\\\server\\printer")
 }
```

***

###PDF Printing

Since version 1.1.9, qz-print allows printing PDF files directly to a printer. This functionality is experimental and uses a 3rd party renderer "PDF-RENDERER". 

 > **Note:** This feature will not work with many raw printing devices, such as Zebra, Epson, Citizen printers. The data is sent in PostScript format, which is more common for LaserJet printers. USE WITH CAUTION!

```
 function printPDF() {
      // Make sure pdf-renderer.jar is in the "./lib" folder
      // Append the PDF
      qz.appendPDF(window.location.href + "/../sample.pdf");

      // Very important for PDFs, use "printPS()" instead of "print()"
      qz.printPS();
   }
```

***CUPS/Linux PDF Printing:*** Please note, there is a bug preventing margins from working properly on some versions of CUPS: http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=6726691

***

###Printing Images

Experimental support for appending printer-specific images by url and/or Base64.

```
  // *Note 1:  Applet will append special raw markup, i.e. ^GFA, char(27), etc
  // *Note 2:  Image width and image height must be divisible by 8
  // *Note 3:  Newline/Carriage Return must be appended manually
  // *Note 4:  Images should be strictly black and white

  // Zebra (EPL):
  qz.appendImage("image.png", "EPL");
  while (!qz.isDoneAppending()) {} // wait
  qz.append("\r\n");          

  // Zebra (ZPLII):
  qz.appendImage("image.png", "ZPLII");
  while (!qz.isDoneAppending()) {} // wait
  qz.append("\r\n");  

  // Zebra (CPCL):
  qz.appendImage("image.png", "CPCL");
  while (!qz.isDoneAppending()) {} // wait
  qz.append("\r\n"); 
  

  // Epson (ESCP):
  qz.appendImage("image.png", "ESCP");
  while (!qz.isDoneAppending()) {} // wait
  qz.append("\r\n");

  // Base64
  qz.appendImage("data:image/png;base64,AAAAAAAAA...", "ZPLII");
  qz.append("\n");

  // DeskJet/LaserJet, etc (don't mix with raw devices)
  // Paper size/orientation since version 1.4.5
  qz.setPaperSize("210mm", "297mm");  // A4
  // qz.setPaperSize("8.5in", "11.0in");  // US Letter
  qz.setAutoSize(true);               // Preserve proportions
  qz.setOrientation("landscape");     // Default is "portrait"
  qz.appendImage("image.png");        // Append our image.  Note: Wait for this to finish, or implement "jzebraDoneAppending()"
  qz.print();
```

***

###HTML Printing

1. Since version 1.4.5, qz-print can print advanced HTML components by rendering an HTML component to an image using the html2canvas jQuery plugin (bundled in the /dist/js folder).

```
   // HTML
   <body id="content" bgcolor="#FFF380"> ... 
   <canvas id="hidden_screenshot" style="display:none;" /> ...

   // JavaScript (jQuery)
   $("#content").html2canvas({ 
            canvas: hidden_screenshot,
            onrendered: function() {
               qz.append64($("canvas")[0].toDataURL('image/png'));
               qz.printPS();
            }
       });
```

 > **Note:** HTML id #content can be virtually any HTML component. HTML id hidden_screenshot is a temporary place to draw the content and should be set display=none to prevent the render from becoming visiable.

1. Since version 1.3.2, qz-print has the ability to print basic HTML components to a PostScript style printer directly from the browser. (PostScript printers include all major LaserJet, DeskJet, PSC, Home Printers, etc). Mileage may vary across different operating systems. Please file a bug report using ISSUES link above if you encounter issues.

```
   // Basic HTML Printing
   qz.appendHTML("<html><h1><font color=Red>Hello world!</font></h1>qz-print HTML Printing Demo</html>");
   qz.printHTML();




   // Printing using extra spaces, fixed font, dashes
   var text = "*no-line-break*       Hello from ’qz-print’       *no-line-break*";

   // Fix whitespace and special character behavior
   text = text.replace(/ /g, "&nbsp;").replace(/’/g, "'").replace(/-/g,"&#8209;");      

   qz.appendHTML('<html><table border=1 style="font-size:10pt; font-face:\'Courier New\';"><tr><td>' + text + '</td></tr></table></html>');

   qz.printHTML();




   // Printing an existing HTML file
   qz.appendHTMLFile("../form.html");

   // Wait for append to finish
   while (!qz.isDoneAppending()) { // wait }

   qz.printHTML();
```

 > **Linux HTML Printing:** There is a bug preventing margins from working properly on Linux: http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=6726691

***

###Serial Communication

Since version 1.6.0, You can send and receive data using the jSSC plugin (requires /dist/lib/jssc_qz.jar).

```
   // List serial ports
   qz.findPorts();

   function jzebraDoneFindingPorts() {
      var ports = qz.getPorts().split(",");
      for (p in ports) {
         alert(ports[p]);
      }
   }

 
   // Open a serial port
   qz.openPort("COM1"); //Can be dev/ttyS0, /dev/ttyUSB0, depending on platform
      
   function jzebraDoneOpeningPort(portName) {
      alert("Port [" + portName +  "] is open!");
   }


   // Send serial data
   // Beggining and ending patterns that signify port has responded
   // chr(2) and chr(13) surround data on a Mettler Toledo Scale
   qz.setSerialBegin(chr(2));
   qz.setSerialEnd(chr(13));
   // Baud rate, data bits, stop bits, parity, flow control
   // "9600", "7", "1", "even", "none" = Default for Mettler Toledo Scale
   qz.setSerialProperties("9600", "7", "1", "even", "none");
   // Send raw commands to the specified port.
   // W = weight on Mettler Toledo Scale
   qz.send(document.getElementById("port_name").value, "\nW\n");
      
      
   // Retrieve serial response (automatically called)
   function jzebraSerialReturned(portName, data) {
      alert("Port [" + portName + "] returned data:\n\t" + data);
   }
      
       
   // Close a serial port
   qz.closePort("COM1"); //Can be dev/ttyS0, /dev/ttyUSB0, depending on platform
      
   function jzebraDoneClosingPort(portName) {
      alert("Port [" + portName +  "] is open!");