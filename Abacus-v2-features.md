A list of (potential) features for Abacus v2:

* Use start/end dates instead of submission date to reduce DB and simplify logic. Can help get rid of `SLACK` and enable arbitrary interval reports.
   * Use only one date in usage document
* Remove seconds and minutes time-windows
* Transactions support
   * Redis as queue
   * MongoDB support for revisions
* Audit logging plugin
* Asynchronous pipeline
   * notifications on failure
* Enable bloom filter
* Direct container-to-container communication
* [Distributed tracing](https://github.com/cloudfoundry-incubator/cf-abacus/issues/329)
* Code-base reformat from 80 to 120 columns
* Reporting should handle > 2 000 000 consumers (data items in report)
   * event loop not blocked by reporting
      * CF healthcheck should work fine
      * no OOM due to lots of objects created
      * new requests should be handled and processed in timely manner
   * background processing and persistence?
* Account level aggregation
* Dump logs on test failure
* Use yarn instead of npm
* Move carryover as part of the pipeline
   * generic ping/renew functionality 
   * extend plan with special carryover function
* GraphQL API change (see https://github.com/cloudfoundry-incubator/cf-abacus/issues/786)
   * change `get` to `post`

Details on the major topics can be found here: https://docs.google.com/document/d/15tst4kCnvQ-SiTG4TtM5eXm6hIEhYZ_31BanDKq3h1A/edit?usp=sharing