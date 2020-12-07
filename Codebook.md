# Commercial Bank Customer Retention Prediction

## Codebook

Created on: 12/01/2020

Modified on: 12/06/2020

Author: Zixuan Zhou, Tong Jin

### Description

This wiki page contains the codebook of processed datasets. Note that these two sets share the same feature variables.

### Test Sets

The test set, `x_test`, has two columns: 

1. `cust_no`: Customer unique ID

2. `label`: whether or not a customer will churn.
    - `1` indicates churn.
    - `-1` indicates not churn.
    - `0` indicates no preference.

### Train Sets

#### aum_m(Y)

This data set includes customer's asset at the end of month Y.

| Variable Name | Description                       |
| ------------- | --------------------------------- | 
| cust_no       | custumer's ID (primary key)       |
| X1            | structured deposit balance        |
| X2            | time deposit balance              |
| X3            | demand deposit balance            |
| X4            | financial products balance        |
| X5            | fund balance                      |
| X6            | asset management balance          |
| X7            | loan balance                      |
| X8            | large deposit certificate balance |



