Stupid supply chain :(

# [ML414H](https://www.digikey.com/en/products/detail/seiko-instruments/ML414H-IV01E/1889203)
This is a lithium rechargable battery. For one thing, even including one of these tiny coin cell batteries in a shipment dramatically increases the shipment difficulty. But more importantly, there aren't any. [MS421](https://www.digikey.com/en/products/detail/seiko-instruments/MS421R-IV03E/11696836) is a superior replacement, that there also aren't any of. I have one on backorder, but might cancel it anyway.

## Mitigation
Don't populate this part. This will mean that battery-backed RAM (BBR) of the F9R receiver will fail, but we do what we can. Don't put solder paste on this part footprint when doing the rest of the board. That way, when the part arrives

Among the stuff in BBR is things like almanacs etc. I wonder if this can be saved to flash? If this is the case, then every so often (once every few minutes) we can send a command to send the current contents of BBR to flash. That way BBR retention is never needed.

# [CDBURT diode](https://www.digikey.com/en/products/detail/comchip-technology/CDBURT0530LL-HF/4835669)
This is designed to keep the backup battery from trying to power the main circuit of the F9R. It's just a Schottky diode, so there should be lots of replacements.

## Mitigation
We don't need this if we don't have the coin cell, so the same mitigations apply.

# Level-shifting transistor
This one went through several parts. I originally wanted an SOT-23-6, and I kinda still do, but those are in short supply. I originally got a [UM6K1NTN](https://www.digikey.com/en/products/detail/rohm-semiconductor/UM6K1NTN/650621). Instead, I have several [SSM6N24TU](https://www.digikey.com/en/products/detail/toshiba-semiconductor-and-storage/SSM6N24TU-LF/10380009) parts on order. Unfortunately, this is not an SOT-23-6.

## Mitigation
This part is *smaller* than an SOT-23-6, so it might improve things. Officially it's a custom package, but its dimensions match that of the SC-70-6, the even-smaller-than-small outline transistor package. It is the current package used in the PCB design.

# Regulators
Regulators keep going out of production, into obsolescence. Fortunately there seems to be a de-facto standard. I am now using two from the same family, Toshiba TCE2EF, some [3.3V](https://www.digikey.com/en/products/detail/toshiba-semiconductor-and-storage/TCR2EF33-LM-CT/4503183) and some [1.8V](https://www.digikey.com/en/products/detail/toshiba-semiconductor-and-storage/TCR2EF18-LM-CT/4503176).

# ESD protection diode [USBLC6-2SC6]()
Interestingly, I think I wasn't using the part effectively anyway -- it had six legs, but the upstream and downstream signal were each attached to their own pin, then attached internally. Based on the diagram, it looks like I could do with a 4-pin part:

![6-pin part with pins connected internally](https://raw.githubusercontent.com/kwan3217/rollercoasterometer/develop/doc/Old%20protection%20diode.png)

Q_D+ and R_D+ are connected internally, as are Q_D- and R_D-. It's lots more convenient to have only one signal, and branch off to the protection diode. I suppose they did this the way they did (Chesterton's fence) to make the isolation path super-short. I was tempted to have a long (couple of mm) branch off to the diode, but the datasheet for the part specifically called me out on that, and said to try to route through the pad.

So, we will do it like this:

![6-pin part with 4 channels, 2 unused](https://raw.githubusercontent.com/kwan3217/rollercoasterometer/develop/doc/New%20protection%20diode.png)

![Routing through the pads](https://raw.githubusercontent.com/kwan3217/rollercoasterometer/develop/doc/Protection%20diode%20routing.png)

The part above is described as a two-channel device, and the one below is a four-channel device (with two channels unused). The two-channel device was not in stock. Therefore we will use the four-channel part [USBLC6-4SC6](https://www.digikey.com/en/products/detail/stmicroelectronics/USBLC6-4SC6/725216). Other than the number of channels, these two devices are in the same series and should offer similar results.

# Sensors
I got most of the sensors in separate orders:

* ICM-42688 from ebay
* BMP, BMM, AK, and TLE magnetic sensors in a separate order from [Digikey](http://www.digikey.com/short/f7z3t0hb). I got 5 of each, allowing me to expend two. This order also included some of the LEDs I need.
* ZED-F9R in a separate order from [Digikey](http://www.digikey.com/short/d48r42wq)