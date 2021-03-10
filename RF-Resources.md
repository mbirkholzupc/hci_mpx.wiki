An assortment of RF resources.

# RF Basics

**TI RF Basics**<br/>
Some basic material about RF concepts, including some reference material such as frequency bands. The important slides are: 3-7, 24-26, 28-30.<br/>
[https://www.ti.com/lit/ml/slap127/slap127.pdf](https://www.ti.com/lit/ml/slap127/slap127.pdf)

**RF Polarization**<br/>
Electromagnetic waves can propagate where their waves move "up and down," "left and right" or in a circular/elliptical pattern. Why does this matter? Choice of antenna and also horizontal polarization has better performance close to the ground since the wave doesn't "bump into" the ground.<br/>
[https://www.rfvenue.com/blog/2015/07/01/polarization-polarity-and-polar-pattern-whats-the-difference](https://www.rfvenue.com/blog/2015/07/01/polarization-polarity-and-polar-pattern-whats-the-difference)

**Antenna Patterns**<br/>
This page has some nice pictures of various types of antennas and what the pattern looks like. In other words, it describes which directions the antennas have more or less gain.<br/>
[https://www.cisco.com/c/en/us/products/collateral/wireless/aironet-antennas-accessories/prod_white_paper0900aecd806a1a3e.html](https://www.cisco.com/c/en/us/products/collateral/wireless/aironet-antennas-accessories/prod_white_paper0900aecd806a1a3e.html)

**RTL-SDR Antenna Guide**<br/>
This is a practical guide to using a few dipole rabbit-ears antennas that shipped with the RTL-SDR (software defined radio). It has some good links to an antenna length calculator and some other cool projects (like receiving weather satellite imagery).<br/>
[https://www.rtl-sdr.com/using-our-new-dipole-antenna-kit/](https://www.rtl-sdr.com/using-our-new-dipole-antenna-kit/)

**Fresnel Zone**<br/>
Antennas don't transmit exactly in a straight line. They actually radiate in kind of a football (American football)-shaped pattern. Over long distances this can be important because if your antenna is not high enough, your signal might be obstructed by the ground, even if there's a clear visual line of sight.<br/>
[https://www.everythingrf.com/community/what-is-the-fresnel-zone](https://www.everythingrf.com/community/what-is-the-fresnel-zone)

**Doppler Effect Frequency Shift**<br/>
This can be important if you're moving or the transmitter is moving. If the relative motion is high enough, the radio may actually need to be tuned to a different frequency than the nominal frequency.<br/>
[http://hyperphysics.phy-astr.gsu.edu/hbase/Sound/dopp.html](http://hyperphysics.phy-astr.gsu.edu/hbase/Sound/dopp.html)

# Calculators
**Frequency/Wavelength Calculator**<br/>
Simple equation describing the relationship between frequency and wavelength in electromagnetic waves. May be useful for determining correct antenna length.<br/>
[https://www.everythingrf.com/rf-calculators/frequency-to-wavelength](https://www.everythingrf.com/rf-calculators/frequency-to-wavelength)

**RF Line of Sight Calculator**<br/>
Calculator to determine if radios are in RF line-of-sight of one another.<br/>
[https://www.everythingrf.com/rf-calculators/line-of-sight-calculator](https://www.everythingrf.com/rf-calculators/line-of-sight-calculator)

**Dipole Calculator**<br/>
Calculate the required length of a dipole antenna, like the one that ships with the RTL SDR.<br/>
[http://www.csgnetwork.com/antennaedcalc.html](http://www.csgnetwork.com/antennaedcalc.html)

# Other<br/>
Cool project we can maybe try, receiving weather imagery from a satellite (may not be super-sensitive to pointing, but we should
be able to see a measurable difference if we're pointed optimally):<br/>
[https://www.rtl-sdr.com/using-a-tv-dipole-for-noaa-satellite-reception/](https://www.rtl-sdr.com/using-a-tv-dipole-for-noaa-satellite-reception/)