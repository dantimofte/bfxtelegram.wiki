## Introduction
The command /graph return a picture containing the hourly candle chart, the active order book, volume and RSI
In the candle chart current price and active orders will be displayed with  horizontal lines across the chart
## Usage
```
/graph iotusd
/graph
```
The parameter "symbol" is mandatory if a default symbol is not set.


## Options
- /option graphtheme standard
- /option graphtheme colorblind
- /option graphtheme monochrome
- /option defaultpair symbol

## Examples
Graph using the standard color theme.
- /graph iotusd
![Output](https://i.imgur.com/wjbpje7.jpg)

Graph using the colorblind theme.
- /graph ethusd
![Output](https://i.imgur.com/1l3lM3S.jpg)

Graph using the monochrome theme.
- /graph btcusd
![Output](https://i.imgur.com/Z7v5vUR.jpg)
