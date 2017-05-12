There are two metric types in Abacus:
* **discrete**, also known as _stateless_, _"historical" and "log-like"_
* **time-based**, also known as _stateful_

Below you can find the characteristics of the two metric types in Abacus:

# Discrete

These metrics are _stateless_. They resemble message logs, since you simply submit them to Abacus. When you request an aggregated result from Abacus, it goes through the history of events and performs calculations, based on the defined formulas.

The object store plan is the typical use-case for discrete metrics. You submit the amount of storage used in the store in a log-like historical manner. Abacus then calculates the total amount spent.

The discrete metrics are usually quite simple and deal with simple numbers in both measures and metrics.

# Time-Based

Time-based metrics are _stateful_. You store the state of the resource instance and use it to calculate the result on request.

The linux-container plan contains the gigabytes **per hour**. The usage is ongoing and grows over time.

It is important to note that time-based metrics often use compound data structures to keep track of the usage. For example, you submit the previous and the current measures of the container resource to calculate the GB/h usage.