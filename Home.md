# FORT
## Fingerprinted Onion Response Tag [FORT] is a new HTML based standard implemented by onion.live and several darknet services to fight phishing attacks.

### Why FORT?
As many of us know there are various implementations that exist to achieve the same reason.
Most of them rely on using a signed mirror file that's either stored in a separate .txt file on the webserver or behind a captcha.
We have 2 problems with that:
a. They are not standardized. Every site implements it's own captcha or use a different algorithm to sign the key. with no central key authority. This can be easily faked as we have analyzed several phishing mirrors with forged signatures.
This results in poor user experience and make it even harder for programmers to automate the verification process.
b. TOR is slow as a network. If several requests have to be made in order to reach the signature and the public key. Crypot verification would be more of a roadblock than a useful cryptographic analysis tool.

FORT are HTML <script> non-executable tags that are designed to be present in the <head> section of the HTML itself. It provides a way of verifying the page without additional requests while allowing for standardization to take place so developers can build on top of it.


### How does FORT work in theory?
