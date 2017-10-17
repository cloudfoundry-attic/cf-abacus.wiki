To calculate the average sum of all measures use the following plan:
<details><summary>Average sum plan</summary>

```javascript
{ 
  plan_id: 'average_value', 
  measures: [{ 
    name: 'store', 
    unit: 'BYTE' 
  }], 
  metrics: [{ 
    name: 'store', 
    unit: 'GIGABYTE', 
    type: 'discrete', 
    meter: (m) => new BigNumber(m.warm_store).div(1073741824).toNumber(),
    accumulate: (a, c, start, end, from, to, twCell) => a ? 
        { sum: a.sum + c, count: a.count + 1, avg: (a.sum + c) / (a.count + 1) } : 
        { sum: c, count: 1, avg: c }
  }]
}
```
</details>