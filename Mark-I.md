# Wired ISfM

#### Parts List
* 1 x 2032 (2x) Coin Cell Battery Holder - [Adafruit](https://www.adafruit.com/product/783)
* 10 x USB-A 2.0 Receptacle Connector (Through Hole) - [Digikey](https://www.digikey.com/product-detail/en/amphenol-commercial-products/UE27AE54100/UE27AE54100-ND/1972254)
* 1 x 12mm Tactile Switch - [Adafruit](https://www.adafruit.com/product/1119)
* 1 x 5mm LED - [Adafruit](https://www.adafruit.com/product/301) (I like blue)
* 1 x Resistor (to match LED) [link](http://led.linear1.org/1led.wiz)
* Perfboard (0.1" spacing) - [Adafruit](https://www.adafruit.com/product/2670) or [Sparkfun](https://www.sparkfun.com/products/13268) or [Digikey](https://www.digikey.com/product-detail/en/vector-electronics/8015/V2009-ND/415998)
* 2 x 2-position screw terminals - [Sparkfun](https://www.sparkfun.com/products/8432)
* 10 x USB Cables (A to Mini B)
  * For custom length cables:
  * USB A Plugs - [Digikey](https://www.digikey.com/product-detail/en/assmann-wsw-components/A-USBPA-2/AE10637-ND/2170553) or [Adafruit](https://www.adafruit.com/product/1387)
  * USB Mini B Plugs - [Digikey](https://www.digikey.com/product-detail/en/hirose-electric-co-ltd/UX40A-MB-5P/H2958-ND/597534) or [Adafruit](https://www.adafruit.com/product/1389)
  * minimum 2 conductor wire - [example from Digikey](https://www.digikey.com/product-detail/en/alpha-wire/1172C-SL005/A120-100-ND/204532) or [example from Digikey](https://www.digikey.com/product-detail/en/alpha-wire/1174C-SL005/A122-100-ND/204538)
    * 8-conductor Cat-5/ethernet works too

## USB Receptacle Construction
1. Cut a long strip of the perfboard  
   width - 4 holes, with half-holes on either side (~0.6" or 1.5cm) - )OOOO(  
   length - mine is 13.5cm (5.25")  
2. Space out the USB receptacles so there are 2 holes in between. Crimp the sides of the receptacles around the edge of the board.  
   [![](http://i.imgur.com/t0h9i5Lm.jpg)](http://imgur.com/t0h9i5L)  
3. Chain together the outermost pins of the receptacles, one chain down each side (yellow wires in above image)  
   These are the power and ground pins  
   ![](http://i.imgur.com/dF9La4hm.jpg)
4. Solder the pins and wires to the underside of the board.
5. Solder in a screw terminal on one end of the board and add jumper wires to connect to each side of the USB receptacles. Polarity does not matter, just keep track of it. I usually use a black permanent marker to color the "Ground" side.
6. **OPTIONAL** _(but recommended)_: cover the back of the perfboard (soldered connections) with something to prevent electrical shorts. Silicone, hot glue, epoxy...

## Trigger Construction
1. Cut another piece of perfboard: 1"/2.5cm wide, 2.5"(6cm) long  
   [![](http://i.imgur.com/X8tpjocm.jpg)](http://imgur.com/X8tpjoc)  [![](http://i.imgur.com/0kOoj5cm.jpg)](http://imgur.com/0kOoj5c)  
2. Follow the wiring diagram below, the exact positions are not important
3. Once all the connections are made (soldered), affix the battery back on the back of the perfboard using your favorite adhesive (e.g. hot glue, epoxy)
  * carry some of the adhesive over to the front to tack down the battery wires and give some strain relief.