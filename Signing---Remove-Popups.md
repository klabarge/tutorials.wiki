1. [Generate Signing Keys](#generate-signing-keys)
1. [Setup Server-Side Function](#server-side)
2. [Configuration type 1: Server-side signing](#server-side-signing)
   * front-end function
   * back-end function
3. Configuration type 2: Client-side signing
4. Troubleshooting
5. Advanced

### Generate Signing Keys

In order to remove the dialogue warnings, a certificate and private trusted by the root certificate in QZ Tray must be generated. "Premium Support" and "Company Branded" customers may generate a `digital-certificate.txt` and `private-key.pem` [through our portal following these steps](https://qz.io/wiki/generate-certificate)

### Server-Side Signing

Utilizing a back end function / controller is the preferred method for implementing signing. If a 100% client-side solution is mandatory, please skip this step and go to [Client side - JavaScript Signing](#javascript-signing).

#### Your back end function

Essentially any server-side language is supported as long as it is capable of returning a base64 signature. Examples in other languages including: Ruby, Python, JavaScript, C#, J#, Java, ASP and VB can be [found here](#https://github.com/qzind/tray/tree/2.0/assets/signing)

#### Your client side function

`qz.security.setCertificatePromise` must be present in your JavaScript.

`fetch()` can be replaced with any ajax library of choice (`$.ajax()`, `xhr`, `PageMethods`, etc). We will use `fetch()` in the example below to retrieve the contents of the `digital-certificate.txt`.

```js
qz.security.setCertificatePromise(function(resolve, reject) {
   fetch("assets/signing/digital-certificate.txt", {cache: 'no-store', headers: {'Content-Type': 'text/plain'}})
      .then(function(data) { data.ok ? resolve(data.text()) : reject(data.text()); });
});
```