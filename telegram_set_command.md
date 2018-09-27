## Introduction
Using this command you can set some default parameters to be used for the other commands

## Usage
/set option value

## Valid options  and values 
- /set graphtheme [standard,colorblind,monochrome] (used for /graph)
- /set defaultpair [symbol] (used for /graph)
- /set calctype [type] (used for /calc)
- /set getbalance symbol1 symbol2 ... symboln

## Examples
```
/set defaultpair iotusd
defaultpair was set to iotusd

/set graphtheme monochrome
raphtheme was set to monochrome

/set calctype position_tIOTUSD
calctype was set to position_tIOTUSD

/set getbalance iot usd btc eth
getbalance was set to ['iot','usd','btc','eth']
```
