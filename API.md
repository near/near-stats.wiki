# General
## API Prefix
```/api/{api_version}/{network}/```  
Example complete path ```http://stats.near.org/api/v1/mainnet/apps/acounts/total```

## ```api_version``` Options
* ```v0``` - Static data
* ```v1``` - Live Data from [NEAR Analytics](https://github.com/near/near-analytics/)


## ```network``` Options
* ```testnet```  
* ```mainnet```

  
# Endpoints
## Apps
### ```/apps```
_NEAR Ecosystem App Information_
#### [Source](https://github.com/near/ecosystem)

#### Parameters
* ```app``` - App slug

#### Sample Output
```json
[
{"slug":"taker-protocol","title":"Taker Protocol","oneliner":"A multi-strategy NFT loan protocol to optimize liquidation on NFT assets across chains.","website":"https://twitter.com/TakerProtocol","category":"nft, defi, app","status":"building","contract":"","logo":"https://github.com/near/ecosystem/raw/main/img/taker-logo.png"},
{"slug":"berry-cards","title":"Berry Cards","oneliner":"Selecting berry hot boards from the berryclub.","website":"https://berry.cards/","category":"app, nft","status":"","contract":"cards.berryclub.ek.near","logo":"https://github.com/near/ecosystem/raw/main/img/berry-cards.png"},
]
```

### ```/apps/accounts/total```
_Total new accounts per day (cumulative) per app_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

#### Sample Output
```json
[
{"app":"berry-club","collected_for_day":"2020-11-07T00:00:00.000Z","cumulative_total_accounts":103},
{"app":"berry-club","collected_for_day":"2020-11-08T00:00:00.000Z","cumulative_total_accounts":156},
{"app":"berry-club","collected_for_day":"2020-11-09T00:00:00.000Z","cumulative_total_accounts":246}
]
```
  
### ```/apps/accounts/growth```
_Total new accounts per day (cumulative), starting from 0 on the ```start``` day per app_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

#### Sample Output
```json
[
{"app":"berry-club","collected_for_day":"2020-11-07T00:00:00.000Z","cumulative_total_accounts":103},
{"app":"berry-club","collected_for_day":"2020-11-08T00:00:00.000Z","cumulative_total_accounts":156},
]
```

### ```/apps/accounts/summary```
_Summary account data per app for the past 30, 60 & 90 days_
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
_Total new accounts per app per day_
#### [Source]()
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"2020-11-07T00:00:00.000Z","app":"berry-club","new_accounts_count":103},
{"collected_for_day":"2020-11-08T00:00:00.000Z","app":"berry-club","new_accounts_count":53},
{"collected_for_day":"2020-11-09T00:00:00.000Z","app":"berry-club","new_accounts_count":90},
]
```

  
## Accounts
### ```/accounts/total```
_Total new accounts per day_
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"2020-07-21T04:00:00.000Z","cumulative_total_accounts":"9"},
{"collected_for_day":"2020-07-22T04:00:00.000Z","cumulative_total_accounts":"10"},
{"collected_for_day":"2020-07-23T04:00:00.000Z","cumulative_total_accounts":"17"},
]
```

### ```/accounts/growth```
_Total new accounts per day (cumulative), starting from 0 on the ```start``` day_
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"2020-07-21T04:00:00.000Z","cumulative_total_accounts":"0"},
{"collected_for_day":"2020-07-22T04:00:00.000Z","cumulative_total_accounts":"1"},
{"collected_for_day":"2020-07-23T04:00:00.000Z","cumulative_total_accounts":"8"},
{"collected_for_day":"2020-07-24T04:00:00.000Z","cumulative_total_accounts":"13"},
]
```

### ```/accounts/daily```
_New accounts per day_
#### [Source](https://github.com/near/near-analytics/blob/main/aggregations/db_tables/daily_new_accounts_count.py)
  
#### Parameters
* ```start``` - Start Date
* ```end``` - End Date

#### Sample Output
```json
[
{"collected_for_day":"2020-07-21T04:00:00.000Z","new_accounts_count":9},
{"collected_for_day":"2020-07-22T04:00:00.000Z","new_accounts_count":1},
{"collected_for_day":"2020-07-23T04:00:00.000Z","new_accounts_count":7},
{"collected_for_day":"2020-07-24T04:00:00.000Z","new_accounts_count":5}
]
```
