A list of (potential) features for Abacus v2:

* [Asynchronous pipeline](https://docs.google.com/document/d/15tst4kCnvQ-SiTG4TtM5eXm6hIEhYZ_31BanDKq3h1A/edit?usp=sharing)
* Enable bloom filter
* Direct container-to-container communication
* Use start/end dates instead of submission date to reduce DB and simplify logic. Can help get rid of `SLACK` and enable arbitrary interval reports.
* Reporting cannot handle > 3000 consumers
   * event loop is blocked by reporting
      * causes CF health check to restart the app
      * OOM due to lots of objects created
      * new requests cannot be handled
      * request times out
   * we need background processing and persistence

