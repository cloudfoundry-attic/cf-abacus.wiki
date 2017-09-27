There are a few predefined plans available in Abacus. You can find the examples with the metrics contained for each plan in the examples below.

* [object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js)
   * storage space
   * number of API calls
* [basic analytics](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-analytics.js)
   * average number of instances
   * number of API calls
* [linux container](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-linux-container.js)
   * memory usage [GB/h]

_**Note:**_ The basic analytics metrics use deprecated formulas and you can use them as a reference on how to migrate from the formulas to the new functions format. 

The provided metering functions are formatted in accordance to the nodejs environment. If you decide to enter the same examples using the [dashboard](https://github.com/cloudfoundry-incubator/cf-abacus-broker/wiki/Development-Tutorial) you don't need to convert them toString() as this is done implicitly by the dashboard for you.  
