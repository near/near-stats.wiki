# General
## API Prefix
```/api/{api_version}/{network}/```

## ```api_version``` Options
* ```v1```

## ```network``` Options
* ```testnet```  
* ```mainnet```

  
# Endpoints
## Apps
### ```/apps```
_NEAR Ecosystem App Information_
#### [Source](https://github.com/near/ecosystem)

### ```/apps/accounts/total```
_Total new accounts per day (cumulative)_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "app_id": "app_1", "total_accounts":123456},
{"collected_for_day":"1/1/21", "app_id": "app_2", "total_accounts":678900},
{"collected_for_day":"1/2/21", "app_id": "app_1", "total_accounts":123789},
{"collected_for_day":"1/2/21", "app_id": "app_2", "total_accounts":678999},
]
```
  
### ```/apps/accounts/growth```
_Total new accounts per day (cumulative), starting from 0_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "app_id": "app_1", "total_accounts":0},
{"collected_for_day":"1/1/21", "app_id": "app_2", "total_accounts":0},
{"collected_for_day":"1/2/21", "app_id": "app_1", "total_accounts":123},
{"collected_for_day":"1/2/21", "app_id": "app_2", "total_accounts":234},
]
```

### ```/apps/accounts/summary```
_Summary per app - the past 30, 60 & 90 days_
#### [Source]()
  
#### Parameters
* ```limit``` - Number of apps to return, ordered by highest accounts
* ```date``` - Effective Date

#### Sample Output
```json
[
{"date":"1/1/21", "app_id": "app_1", "total_accounts":0, "30_days_ago":100, "60_days_ago":200, "90_days_ago":300},
{"date":"1/1/21", "app_id": "app_2", "total_accounts":0, "30_days_ago":50, "60_days_ago":150, "90_days_ago":250},
]
```

### ```/apps/accounts/daily```
_Total new accounts per day_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "app_id": "app_1", "total_accounts":12},
{"collected_for_day":"1/1/21", "app_id": "app_2", "total_accounts":15},
{"collected_for_day":"1/2/21", "app_id": "app_1", "total_accounts":6},
{"collected_for_day":"1/2/21", "app_id": "app_2", "total_accounts":50},
]
```

  
## Accounts
### ```/accounts/total```
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "total_accounts":123456},
{"collected_for_day":"1/2/21", "total_accounts":234567},
]
```

### ```/accounts/growth```
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "total_accounts":0},
{"collected_for_day":"1/2/21", "total_accounts":1234},
]
```

### ```/accounts/daily```
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"1/1/21", "total_accounts":234},
{"collected_for_day":"1/2/21", "total_accounts":123},
]
```
