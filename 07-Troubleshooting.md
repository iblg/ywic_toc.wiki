# The needle doesn't withdraw from your vial
This may be caused by some problem in the computer, such as an automatic software update. But I am not sure -- it seems to happen once in a while, somewhat randomly. Regardless, it will manifest in some of your samples not running, with the needle remaining in a sample vial.

To remediate,
1. Click on the sample table that is connected to your instrument (presumably, your own measurement), or open a new sample table and click `Connect`.
2. Click on `Instrument` > `Maintenance` > `Mechanical Check`.
3. Navigate to `ASI`. (`ASI` is the name of the autosampler).
4. Click on `Arm` > `Upper Limit`. The arm should raise up.
5. Restart your measurement.

# Small, sawtooth peaks
The reactor has likely broken.
1. Click `Shutdown` to end your run and safely turn off the instrument. 
 > This is important so the reactor will begin cooling down (it takes several hours). Only once the reactor is cool can any maintenance or inspection be done. 
2. Contact a superuser.
