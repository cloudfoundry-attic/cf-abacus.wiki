Measures and metrics are grouped into a single entity - the plan. Plans provide resource providers with a way to express the relationship between the measures and metrics. For example, if you need two measures in order to be able to calculate the value of a metric, you can group the two measures and the metric into a metering plan.

Based on what the plan does, there are three plan categories: _metering_, _rating_, and _pricing_.

# Metering Plan

The metering plan defines the metering part of the calculations that Abacus will execute. You can use the `meter`, `accumulate`, and `aggregate` functions with a metering plan. See [object storage metering plan](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js).

# Rating Plan

A rating plan defines the rating calculations. You can use the `charge` and `rate` functions with this metering plan. See [example rating plan](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/object-rating-plan.js).

# Pricing Plan

A pricing plan defines the pricing on per-measure basis. See [pricing plan](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/pricing/object-pricing-standard.js) for more details on the exact format.