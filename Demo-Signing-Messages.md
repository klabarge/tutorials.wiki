1. [Generate your signing keys](#generate-signing-keys)
1. [Setup the Sample Environment](#setup-the-sample-environment)
1. [Option 1 - Server Side Signing](#server-side-signing)
   * Modify sign-message.php
   * Modify setCertificatePromise
   * Modify setSignaturePromise
1. [Option 2 - Client Side Signing](#client-side-signing)

## Generate Signing Keys
In order to remove the dialogue warnings, a certificate and private trusted by the root certificate in QZ Tray must be generated. "Premium Support" and "Company Branded" customers may generate a `digital-certificate.txt` and a `private-key` in `pem` and `pfx` formats [through our portal](https://qz.io/wiki/generate-certificate)

* [Reference this guide to generate your signing keys](https://qz.io/wiki/generate-certificate)

## Setup the sample environment
For demonstration purposes, QZ Tray ships with `sample.html` for a complete demo of the product and features. We will be using this as a baseline for this tutorial.

1. Copy the `demo` folder that's installed with the client to your webserver
   * Windows: `C:\Program Files\QZ Tray\demo`
   * MacOS: `/Applications/QZ Tray.app/demo`
   * Linux: `/opt/qz-tray/demo`

1. Copy the keys you generated from the previous step to the demo folder on your webserver.
<img width="517" alt="image" src="https://user-images.githubusercontent.com/12505463/151089951-5bed0603-39b8-4f1d-bb3c-855ce68236ad.png">

## 

## Edit the Server-Side Function

In the folder `demo\assets\signing` you will find examples for various languages. For this demo, we will be using PHP (sign-message.php)

1. Edit the `sign-message.php script`
1. Edit the line `$KEY = 'private-key.pem';` to the path of the private-key.pem we moved to the server in the previous step
   ```diff
   - $KEY = 'private-key.pem';
   + $KEY = 'demo\private-key.pem';
   ```

## Edit the JavaScript Functions

### setCertificatePromise
1. Edit the `sample.html` page in the root of the demo folder and find the `setCertificatePromise()` function

1. This function has the contents of a `digital-certificate.txt` pasted in for demo purposes. We are going to use `fetch` (AJAX) instead. 
   * Delete everything inside of this function until it looks like the below
   * Make sure the path to your `digital-certficate.txt` is correct! You should be able to navigate to the URL through the browser and see the contents of this file

   ```js
    qz.security.setCertificatePromise(function(resolve, reject) {
       fetch("demo/digital-certificate.txt", {cache: 'no-store', headers: {'Content-Type': 'text/plain'}})
          .then(function(data) { data.ok ? resolve(data.text()) : reject(data.text()); });
    });
   ```

### setSignaturePromise
1. Edit the `sample.html` page in the root of the demo folder and find the `setSignaturePromise()` function.
1. The demo is set to `resolve();` without receiving a signature (therefore there are warning dialogues). We need to point this function to the PHP controller we created earlier
   * Edit this function until it looks like the below
   * Make sure the URL in the `fetch()` is correct!

```js
   qz.security.setSignaturePromise(function(toSign) {
      return function(resolve, reject) {
         fetch("/demo/assets/signing/sign-message.php?request=" + toSign, {cache: 'no-store', headers: {'Content-Type': 'text/plain'}})
            .then(function(data) { data.ok ? resolve(data.text()) : reject(data.text()); });
        };
    });
```