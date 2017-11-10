# Scaling Abacus

## Profiles
Abacus supports several profiles defined in https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/etc/apps.rc. You can use these profiles when starting, stopping or deploying Abacus to Cloud Foundry.

For example you can push Abacus pipeline meant to handle more load by pushing it with profile `large`:
```
npm run cfpush -- large
```

The profiles inherit from the `default` profile. This allows the profiles to specify only the settings that are specific for this profile. All Abacus applications have an `.apprc` file. This file details the application settings for each profile.

The settings overridden in the profiles most often include the number of instances, applications and db partitions for the application. For example the [Accumulator settings](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/aggregation/accumulator/.apprc) defines the following profiles:
* `default` with 1 application / 1 instance
* `small` with 2 apps / 1 instance
* `medium` with 4 apps / 1 instance
* `large` with 6 apps / 1 instance

The [Reporting settings](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/metering/collector/.apprc) define the profiles as:
* `default`: 1 application / 1 instance / 1 db partition
* `small`: 1 app / 2 instances / 2 db partitions
* `medium`: 1 app / 2 instances / 4 db partitions
* `large`: 1 app / 6 instances / 6 db partitions

You can modify the profiles or add additional ones to comply with the needs of your own installation.

