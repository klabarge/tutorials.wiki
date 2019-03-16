### Compatibility

* :white_check_mark: 2.1 | :no_entry: 2.0 | :no_entry: 1.9 | [...](Roadmap)

### Objective

* Retrieve status information from printers (.e.g. out of paper, offline, etc.).

### List for Printers

   ```js
   // specific printer
   qz.printers.startListening("Zebra");

   // all printers
   qz.printers.startListening();
   ```

### Get status
   ```js
   qz.printers.getStatus();

   //
   qz.printers.setPrinterCallbacks(function(streamEvent) {
        console.log(streamEvent.message, streamEvent.severity);
    });
   ```

### Stop listening

   ```js
   qz.printers.stopListening();
   ```

### Full example

   ```js
   function getPrintersStatus () {
      // get the printer, and pass it into the next function
      qz.printers.find("Printer Name").then(function(printer) {
         // listen to the printer
         qz.printers.startListening(printer).then(function(){
            // get the status
            qz.printers.getStatus().then(function() {
               //console.log the message
               qz.printers.setPrinterCallbacks(function(streamEvent) {
                  console.log(streamEvent.message, streamEvent.severity);
               });
            });
        });
      }).catch(function(e) { console.error(e); });
   };
   ```

![image](https://user-images.githubusercontent.com/12505463/54481694-5f78b900-480e-11e9-8b1f-400b2601aba0.png)
