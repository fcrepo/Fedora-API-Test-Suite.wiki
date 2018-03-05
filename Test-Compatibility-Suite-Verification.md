This page tracks the conformance of the Fedora-API-Test-Suite to the [Fedora API Specification](https://fcrepo.github.io/fcrepo-specification). Verification in this context means that the tests as written match the actual specification, such as numbering notation and responses. It also compares the resulting conformance with the current status against [fcrepo4/master](https://github.com/fcrepo4/fcrepo4), which is the Fedora on Modeshape reference implementation.

***
Verification status as of 3/5/2018:

| Test | Conforms to spec | Actual status on fcrepo4 | Notes |
| --- |:---:| :---:| :---: |
| 1.1.1.z Example test spec at https://github.com/fcrepo4-labs/Fedora-API-Test-Suite/commit/38c974bb7a03337975f63a978fcf640c43942d62 | NO | passing at | Response status code incorrect; fcrepo4 should not be passing |
