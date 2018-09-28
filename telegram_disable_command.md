## Introduction
The command /disable is used to add bitfinex messages to the list of disabled types.
## Usage
  - /disable [msgtype](https://docs.bitfinex.com/v2/docs/abbreviations-glossary)


## Example
```
Dan Timofte, [Sep 28, 2018 at 11:08:44 AM]:
/disable fcs

InfoFinex, [Sep 28, 2018 at 11:08:44 AM]:
Done, disabled messages are : fos ws ps fls fcu fte fcn ftu fcs

Dan Timofte, [Sep 28, 2018 at 11:09:18 AM]:
/disable on-req

InfoFinex, [Sep 28, 2018 at 11:09:18 AM]:
Done, disabled messages are : fos ws ps fls fcu fte fcn ftu fcs on-req

Dan Timofte, [Sep 28, 2018 at 11:09:22 AM]:
/disable ou-req

InfoFinex, [Sep 28, 2018 at 11:09:23 AM]:
Done, disabled messages are : fos ws ps fls fcu fte fcn ftu fcs on-req ou-req

Dan Timofte, [Sep 28, 2018 at 11:09:33 AM]:
/disable none

InfoFinex, [Sep 28, 2018 at 11:09:33 AM]:
 msg_type is invalid, valid types are bu ps pn pu pc ws wu os on on-req ou oc oc-req oc_multi-req te tu fte ftu hos mis miu n fos fon fou foc hfos fcs fcn fcu fcc hfcs fls fln flu flc hfls hfts hb uca ou-req wallet_transfer
```