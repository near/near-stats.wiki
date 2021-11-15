## API Prefix
```/api/{api_version}/{network}/```

## ```api_version``` Options
* ```v1```

## Network Options
* ```testnet```  
* ```mainnet```

# Endpoints
## Apps
### ```/apps```
_App Information_

### ```/apps/accounts/total```
_Total new accounts per day (cumulative)_
  
Parameters:
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

### ```/apps/accounts/growth```
_Total new accounts per day (cumulative), starting from 0_

Parameters:
* ```start``` - Start Date
* ```end``` - End Date
* ```limit``` - Number of apps to return, ordered by highest accounts

### ```/apps/accounts/summary```
_Summary per app - the past 30, 60 & 90 days_
* ```limit``` - Number of apps to return, ordered by highest accounts

Parameters:
* ```date``` - Effective Date

### ```/apps/accounts/daily```
_Total new accounts per day_

Parameters:
* ```start``` - Start Date
* ```end``` - End Date

## Accounts
### ```/accounts/total```

Parameters:
* ```start``` - Start Date
* ```end``` - End Date

### ```/accounts/growth```

Parameters:
* ```start``` - Start Date
* ```end``` - End Date

### ```/accounts/daily```

Parameters:
* ```start``` - Start Date
* ```end``` - End Date
