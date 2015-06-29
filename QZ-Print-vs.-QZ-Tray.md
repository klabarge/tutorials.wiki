#What are the differences between QZ Print and QZ Tray?

##QZ Tray

 * Runs as a desktop application
 * Providing a certificate
 * Signing Messages

### Providing the Certificate

A certificate is provided by a new function `getCertificate`.

The certificate can be provided through an $.ajax function, or can be pasted directly into the page (this is a public certificate). The certificate is only for the initial load.  

1. AJAX method

   ```js
   function getCertificate(callback) {
       $.ajax({
          method: 'GET',
          url: 'assets/auth/public-key.txt',
          async: false,
          success: callback // Data returned from ajax call should be the site certificate
   });
   ```

2. Non-AJAX method

 Below is just a small sample of a what the public and intermediate key would look like.
   ```js
   function getCertificate(callback) {
       callback("-----BEGIN CERTIFICATE-----\n" +
           "MIIFAzCCAuugAwIBAgICEAIwDQYJKoZIhvcNAQEFBQAwgZgxCzAJBgNVBAYTAlVT\n" +
   ```

###Signing Messages

1. 

   ```js
   function signRequest(toSign, callback) {
       $.ajax({
           method: 'GET',
           url: '/secure/url/for/sign-message.php?request=' + toSign,
           async: false,
           success: callback // Data returned from ajax call should be the signature
  });
  ```

2. These are the two new functions provided with QZ Tray.  For an in-depth tutorial explaining how to use these functions, visit [Signing Messages](signing-messages) 