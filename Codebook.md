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

This set includes customer's asset at the end of month Y.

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

#### behavior_m(Y)

This set records customers' behaviors in month Y.

Column B6 and B7 only have data if month == [3, 6, 9, 12].

| Variable Name | Description                     |
| ------------- | ------------------------------- |
| cust_no       | custumer's ID (primary key)     |
| B1            | mobile banking login times      |
| B2            | transfer-in times               |
| B3            | transfer-in money amount        |
| B4            | transfer-out times              |
| B5            | transfer-out money amount       |
| B6            | latest transfer time            |
| B7            | number of transfers in a season |

#### big_event_Q(Z)

This set records customers' important behaviors in the season Z.

| Variable Name | Description                                         |
| ------------- | --------------------------------------------------- |
| cust_no       | custumer's ID (primary key)  |
| E1            | account opening date |
| E2            | online banking opening date |
| E3            | mobile banking opening date  |
| E4            | first online banking login date |
| E5            | first mobile banking login date |
| E6            | first demand deposit date |
| E7            | first time deposit date |
| E8            | first loan date |
| E9            | first overdue date |
| E10           | first cash transaction date |
| E11           | first bank-securities transfer date |
| E12           | first transfer at counter date |
| E13           | first transfer via online banking date |
| E14           | first transfer via mobile banking date              |
| E15           | maximum amount transferred out of another bank      |
| E16           | maximum amount transferred out of another bank date |
| E17           | Maximum transfer amount from other bank             |
| E18           | Maximum transfer amount from other bank date        |

#### cunkuan_m(Y)

This set contains customers' deposits in month Y.

| Variable Name | Description                 |
| ------------- | --------------------------- |
| cust_no       | custumer's ID (primary key) |
| C1            | deposit products value      |
| C2            | number of deposit products  |

#### cust_avli_Q(Z)

This set contains valid customer IDs in the season Z.

| Variable Name | Description                 |
| ------------- | --------------------------- |
| cust_no       | custumer's ID (primary key) |

#### cust_info_q(Z)

This set contains customer information in the season Z.

| Variable Name | Description |
| ------------- | ------------- |
| cust_no       | custumer's ID (primary key)  |
| l1            | gender |
| l2            | age |
| l3            | class |
| l4            | tag |
| l5            | occupation |
| l6            | deposit customer tag |
| l7            | number of products owning |
| l8            | constellation |
| l9            | contribution |
| l10           | education level |
| l11           | family annual income |
| l12           | field description |
| l13           | marriage description |
| l14           | occupation description |
| l15           | QR code recipient |
| l16           | VIP |
| l17           | online banking client |
| l18           | mobile banking client |
| l19           | SMS client |
| l20           | WeChat Pay client     |