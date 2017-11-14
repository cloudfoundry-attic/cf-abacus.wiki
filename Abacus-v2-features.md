A list of (potential) features for Abacus v2:

## Data format
* Use start/end dates instead of submission date to reduce DB and simplify logic. Can help get rid of `SLACK` and enable arbitrary interval reports.
   * Use only one date in usage document
* Remove seconds and minutes time-windows
* Add facade in front of Abacus
   * get rid of all fields we can
      * resource_id & plan_id -> get them from oauth scope?
      * start & end -> can be backfilled with now()
      * space & consumer -> backfill with "na"
   * allows changes from 1.x to 2.x

## Reporting
* Reporting should handle > 2 000 000 consumers (data items in report)
   * event loop not blocked by reporting
      * CF healthcheck should work fine
      * no OOM due to lots of objects created
      * new requests should be handled and processed in timely manner
   * background processing and persistence?
* [GraphQL API change](https://github.com/cloudfoundry-incubator/cf-abacus/issues/786)
   * change `get` to `post`

## Pipeline
* Asynchronous pipeline
   * notifications on failure
* Work unit: metric
   * accumulate & aggregate on metric
   * this allows us to parallelize & get rid of locks
* Transactions support?
   * Redis as queue
   * MongoDB support for revisions
* Enable bloom filter
* Move carryover as part of the pipeline
   * generic ping/renew functionality 
   * extend plan with special carryover function
* Account level aggregation

## Code & Test
* Code-base reformat from 80 to 120 columns
* Dump logs on test failure
* Use yarn instead of npm

## Other
* Audit logging plugin
* Direct container-to-container communication
* [Distributed tracing](https://github.com/cloudfoundry-incubator/cf-abacus/issues/329)

Details on the major topics can be found here: https://docs.google.com/document/d/15tst4kCnvQ-SiTG4TtM5eXm6hIEhYZ_31BanDKq3h1A/edit?usp=sharing