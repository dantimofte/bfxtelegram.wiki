## Introduction
The command /getbalance will return a list of balances for the currencies in the list defined using /set
## Usage
```
/set getbalance iot usd btc eth
/getbalance
```

## Example
```
User : /set getbalance iot usd btc eth
Bot  : getbalance was set to ['iot', 'usd', 'btc', 'eth']
User : /getbalance
Bot  : 
       exchange ||             margin              || funding  
iot   0.0 : 0.0 || 18789.89463386 : 18789.89463386 || 0.0 : 0.0
usd   0.0 : 0.0 ||  1323.89941347 :  1323.89941347 || 0.0 : 0.0
btc   0.0 : 0.0 ||     0.48257286 :     0.48257286 || 0.0 : 0.0
eth   0.0 : 0.0 ||     1.29374228 :     1.29374228 || 0.0 : 0.0
```