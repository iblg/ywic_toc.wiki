## How much sample do I need?
It depends on your experimental method. 

The instrument only injects between 50 and 150 microliters of water into the combustion chamber (the injection volume is set in your method). However, the instrument withdraws about 1.5 or 2 mL (the tech was not sure the precise amount) for rinsing of the tubes that run through the instrument. To gauge how large your injections are, I recommend setting up your method, running it, and seeing what volume or weight remains.  

The minimum possible sample volume is, therefore, probably 2 mL + whatever dead volume there is in the bottom of the sampling vial that the needle can’t reach + whatever extra sample you want to ensure you don't inject air into the chamber. 

If the instrument performs multiple replicates (which is recommended, to give you better statistics and avoid outliers), it will repeat all of the above for each replicate. This increases the volume consumed: the volume will be the single-replicate volume multiplied by the number of replicates.

### Multi-injection mode vs single-injection mode
There is an option, when setting up a method, to use multi-injection mode. This means that the instrument will only withdraw from your sample vial once. Whatever pre-treatment is done (line rinsing, gas sparging, etc), your measurement replicates will be drawn from the same pre-treated sample.

If multi-injection is not specifically activated, by default, the machine uses single-injection mode. In single-injection mode, the machine will repeat the pre-treatment (line rinsing, gas sparging, etc) for each replicate. This increases the amount of sample considerably for multiple replicates.

Multi-injection mode is therefore desirable if you have little sample volume, or want to run samples faster.

## What happens if I provide too little sample volume to the instrument/run out of sample during my run?
You won’t damage the machine. You will simply inject air into the combustion chamber and measure atmospheric CO2.

## What happens if my sample contains too much carbon? 
If too much CO2 passes by the detector, the detector will have full IR light absorption from all the CO2. It will return a signal that looks like this:

<img width="560" height="268" alt="toc_measurement" src="https://github.com/user-attachments/assets/868161ba-90b3-4aba-9e36-051b48dcc47d" />


**The machine will not alert you if this happens -- it will try to integrate under the peak and blindly report a TOC or NPOC value using the calibration curve you provided. This is inaccurate, since part of the peak is missing. It is very important to manually inspect your peaks if you are close to the instrument detection limit.**

If this happens, dilute your samples and try again. A good rule of thumb is to dilute to between 10 and 100 mg/L TC for best quality data.