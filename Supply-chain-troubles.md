Stupid supply chain :(

# [ML414H](https://www.digikey.com/en/products/detail/seiko-instruments/ML414H-IV01E/1889203)
This is a lithium rechargable battery. For one thing, even including one of these tiny coin cell batteries in a shipment dramatically increases the shipment difficulty. But more importantly, there aren't any. [MS421](https://www.digikey.com/en/products/detail/seiko-instruments/MS421R-IV03E/11696836) is a superior replacement, that there also aren't any of. I have one on backorder, but might cancel it anyway.

## Mitigation
Don't populate this part. This will mean that battery-backed RAM (BBR) of the F9R receiver will fail, but we do what we can. Don't put solder paste on this part footprint when doing the rest of the board. That way, when the part arrives

Among the stuff in BBR is things like almanacs etc. I wonder if this can be saved to flash? If this is the case, then every so often (once every few minutes) we can send a command to send the current contents of BBR to flash. That way BBR retention is never needed.

