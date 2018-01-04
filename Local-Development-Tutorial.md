In order to experiment with the metering service locally and see what suits your scenario best, you can follow the steps below.

#### 1. Create a plan

Plans provide resource providers with a way to express the relationship between the measures and metrics. Based on what the plan is responsible for, there are three categories: _metering_, _rating_, and _pricing_.

There are a few predefined plans available in Abacus. You can find the examples with the metrics contained for each plan in the examples below.
  
<details><summary>Metering Plans</summary>

- [Basic object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-object-storage.js)  - a basic metering plan for **storage space** and **number of API calls**.
- [Basic analytics](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-analytics.js)  - a basic metering plan for **average number of instances** and **number of API calls**.
- [Basic linux container](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/metering/basic-linux-container.js)  - a basic metering plan for **memory usage [GB/h]**.
</details>       
  
<details><summary>Rating Plans</summary>

- [Object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/object-rating-plan.js)  - a rating plan for **storage space** and **number of API calls**.
- [Analytics](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/analytics-rating-plan.js)  - a rating plan for **average number of instances** and **number of API calls**.
- [Linux container](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/rating/linux-rating-plan.js)  - a rating plan for **memory usage**.
</details> 

<details><summary>Pricing Plans</summary>

- [Object storage](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/pricing/object-pricing-basic.js)  - a basic pricing plan for **storage space** and **number of API calls**.
- [Linux container](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/lib/plugins/provisioning/src/plans/pricing/linux-pricing-basic.js)  - a basic pricing plan for **memory usage**.  
</details> 

#### 2. Test your plan

You can use [Plan Tester](https://github.com/cloudfoundry-incubator/cf-abacus/tree/master/lib/config/plan-tester) to check your metering plan. It will show input and output of your plan functions.

> Note: Plan tester supports only metering plans.
  
#### 3. Rebuild and restart Abacus on your local machine

> Note: Abacus requires Node.js >= 6.10.0 and Npm >= 3.10.10

Execute:

```sh
cd cf-abacus

# Bootstrap the build environment
# install the Node.js module dependencies and run the tests
npm run rebuild
```

#### 4. Submit your usage

In order to submit a usage document, you need to use a POST method, which records the resource usage document and processes the Cloud resource usage data it contains.

#### 5. Get reports

In order to retrieve a previously submitted resource usage document, you need to use a GET method.

You can refer to the following [sample script](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/demo/scripts/abacus-get-report.sh).
