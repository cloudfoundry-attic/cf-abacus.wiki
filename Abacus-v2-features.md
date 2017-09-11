A list of (potential) features for Abacus v2:

* Asynchronous pipeline
* Enable bloom filter
* Direct container-to-container communication
* Use start/end dates instead of submission date to reduce DB and simplify logic. Can help get rid of `SLACK` and enable arbitrary interval reports.
* Remove seconds and minutes time-windows
* Code-base reformat from 80 to 120 columns
* Reporting should handle > 2 000 000 consumers (data items in report)
   * event loop not blocked by reporting
      * CF healthcheck should work fine
      * no OOM due to lots of objects created
      * new requests should be handled and processed in timely manner
   * background processing and persistence?

Document with more details on the major topics can be found here:

https://docs.google.com/document/d/15tst4kCnvQ-SiTG4TtM5eXm6hIEhYZ_31BanDKq3h1A/edit?usp=sharing