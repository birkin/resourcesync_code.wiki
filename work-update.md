Draft update on POD ResourceSync work...

* Confirmed that we could successfully access an authorization-protected endpoint using a ResourceSync library -- using an access-token as described in the general POD api documentation.
* Communicated with the developer of the python [resync](https://github.com/resync/resync) library about our need to pass in a header access-token, and supplied experimental working proof-of-concept [implementation-code](https://github.com/Brown-University-Library/resync/commit/ebe09ad706f846bb50f1817455a6d86ff3ff94a8).
* The resync developer stated he would add access-token capability.
* We may experiment further with ResourceSync and will document any POD-related issues that may arise.

---


