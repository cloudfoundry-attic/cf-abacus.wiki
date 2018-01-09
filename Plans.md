[Measures](Measures) and [metrics](Metrics) are grouped into a single entity called a _plan_. Plans provide [Resource providers](Roles#resource-provider) with a way to express the relationship between the measures and metrics. For example, if one needs two measures in order to be able to calculate the value of a metric, it is possible to group the two measures and the metric into a metering plan.

Based on what the plan is responsible for, there are three plan categories: _metering_, _rating_, and _pricing_.

# Metering Plan

The metering plan defines the metering part of the calculations that Abacus will execute. `meter`, `accumulate`, and `aggregate` [functions](Functions) can be used with a metering plan. For example, consider the [object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js) metering plan.

# Rating Plan

The rating plan defines the rating calculations. The `charge` and `rate` [functions](Functions) can be used with a metering plan. For example, see [object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/object-rating-plan.js) rating plan.

# Pricing Plan

The pricing plan defines the pricing on per-measure basis. For example, check the [object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/pricing/object-pricing-standard.js) pricing plan.

## Related Links:

* [Measures](Measures)
* [Metrics](Metrics)
* [Functions](Functions)