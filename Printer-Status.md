### Compatibility

* :white_check_mark: 2.1 | :no_entry: 2.0 | :no_entry: 1.9 | [...](Roadmap)

### Objective

* Retrieve status information from printers (.e.g. out of paper, offline, etc.).

### List for Printers

List to printers:
   ```js
   // specific printer
   qz.printers.startListening("Zebra");

   // all printers
   qz.printers.startListening();
   ```

### Get status
   ```js
   qz.printers.getStatus();

   qz.printers.setPrinterCallbacks(function(streamEvent) {
        console.log(streamEvent.message, streamEvent.severity);
    });
   ```

### Stop listening

   ```js
   qz.printers.stopListening();
   ```
