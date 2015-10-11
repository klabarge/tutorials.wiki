#What is the minimal code needed for QZ Tray?

QZ Tray / QZ Print ships with a [`sample.html`](https://github.com/qzind/qz-print/blob/1.9/sample.html) page that illustrates some examples of what the software can do.  While this page may be great for testing out the software, it can sometimes be difficult to tell what exactly is needed to get QZ Tray up and running in your environment.

The [`sample.html`](https://github.com/qzind/qz-print/blob/1.9/sample.html) page is a beefy 1164 lines of code.  In this tutorial, we will shrink the code down to under 300 lines, creating a minimalist, or bare-bone webpage.

##Code

1. In the `demo` folder of QZ Tray (`QZ Tray\demo\js`) there are several JavaScript files.  Two of these are essential for QZ Tray.
  * `jquery-1.10.2.js` is needed for the jQuery library
  * `qz-websocket.js` is needed for deploying WebSockets

   ```js
      <html>
      <!-- License:  LGPL 2.1 or QZ INDUSTRIES SOURCE CODE LICENSE -->
      <head><title>QZ Print Plugin</title>

      <script type="text/javascript" src="js/3rdparty/jquery-1.10.2.js"></script>
      <script type="text/javascript" src="js/qz-websocket.js"></script>
      <script type="text/javascript">
   ```

1. This next portion of the code is responsible for deploying QZ Tray, getting the trusted certificate, and signing print requests with a private key.  Go to our [Signing Messages](https://qz.io/wiki/signing-messages) tutorial for an in-depth explanation of these functions.

   ```js
      deployQZ();

      function getCertificate(callback) {
          /*
          $.ajax({
              method: 'GET',
              url: 'assets/auth/public-key.txt',
              async: false,
              success: callback // Data returned from ajax call should be the site certificate
          });
          */

      function signRequest(toSign, callback) {
          /*
          $.ajax({
              method: 'GET',
              contentType: "text/plain",
              url: '/secure/url/for/sign-message.php?request=' + toSign,
              async: false,
              success: callback // Data returned from ajax call should be the signature
          });
          */

          //Send unsigned messages to socket - users will then have to Allow/Deny each print request
          callback();
      }
   ```

1. asdfasdf

   ```js
      /**
       * Returns whether or not the applet is not ready to print.
       * Displays an alert if not ready.
       */
      function notReady() {
          // If applet is not loaded, display an error
          if (!isLoaded()) {
              return true;
          }
          // If a printer hasn't been selected, display a message.
          else if (!qz.getPrinter()) {
              alert('Please select a printer first by using the "Detect Printer" button.');
              return true;
          }
          return false;
      }

      /**
       * Returns is the applet is not loaded properly
       */
      function isLoaded() {
          if (!qz) {
              alert('Error:\n\n\tPrint plugin is NOT loaded!');
              return false;
          } else {
             try {
                  if (!qz.isActive()) {
                      alert('Error:\n\n\tPrint plugin is loaded but NOT active!');
                      return false;
                  }
              } catch (err) {
                  alert('Error:\n\n\tPrint plugin is NOT loaded properly!');
                  return false;
              }
          }
          return true;
      }

      /**
       * Automatically gets called when "qz.print()" is finished.
       */
      function qzDonePrinting() {
          // Alert error, if any
          if (qz.getException()) {
              alert('Error printing:\n\n\t' + qz.getException().getLocalizedMessage());
              qz.clearException();
              return;
          }

          // Alert success message
          alert('Successfully sent print data to "' + qz.getPrinter() + '" queue.');
      }
   ```

1. That's it!  The rest of the code in the `sample.html` is not needed for QZ Tray, a prototype function for printing, or HTML5 code.