# Total carbon (TC)
Total carbon measurement works by injecting your sample into a hot glass combustion chamber. The combustion chamber is filled with a catalyst (Pt on Al2O3 beads) and operates between about 680 and 720 Celsius. The combination of the catalyst and the high temperature ensures that carbon in the sample is converted into CO2. This CO2 is carried on a stream of gas (currently, we use CO2-free air, but N2 is also a common carrier gas). The gas passes through a NDIR detector. CO2 is a strong IR absorber, so the concentration of CO2 is proportional to the singal from the detector. You can use a calibration curve to convert signal (area under the curve) to sample concentration.

TC measurement is non-specific -- in principle, all carbon is measured, regardless of its original form. This includes inorganic carbon (dissolved CO2, carbonic acid, bicarbonate, and carbonate).

# Inorganic carbon (IC)
Inorganic carbon measurements do not involve combustion. Instead of sending your sample to the combustion chamber, it is sent to a gas sparging chamber. In this chamber, a stock solution of acid is added automatically by the machine. This converts all of the inorganic carbon in your sample (carbonic acid, bicarbonate, and carbonate) into carbonic acid, which can be volatilized. The carrier gas is then bubbled through this sample, carrying away all of the IC as CO2 in the gas stream. This CO2 is then measured by the NDIR detector in the same way as the total carbon.

Since there is no combustion, organic carbon is (in principle) not measured. However, this comes with a caveat: volatile compounds will still be removed by the gas, meaning they will pass by the detector. If they absorb IR light in the same range as CO2, they may be measured alongside the CO2, which will give you inaccurate measurements.

# Total organic carbon (TOC) via the subtraction method
Total organic carbon, TOC, can be calculated by separately measuring TC and IC, then subtracting them:

`TOC = TC - IC`

This involves measuring each of your samples twice: once on TC mode and once on IC mode. Note that since you are taking the subtraction of two measurements, you may have a greater error, since you have to account for the error of both the TC and IC measurements.

# Non-purgeable organic carbon (NPOC)
NPOC is measured by first sending your sample to the gas sparging chamber. Like in an IC measurement, once your sample is there, it is acidified, and gas is bubbled through. The gas carries away the inorganic carbon and any purgeable organic carbon. The remaining sample is then sent to the combustion chamber, where it is converted into CO2. This gas stream gets sent to the detector.

NPOC is sometimes preferable over the TC - IC method if you have a very low concentration of organic carbon.

# Purgeable organic carbon (POC)
POC measurement is done by first sending the sample to the sparging chamber. Acid is added, and gas is sparged through the sample. This removes all of the inorganic carbon and the purgeable organic carbon. The gas stream carrying the IC + POC is directed through a bed of LiOH, which captures CO2 as Li2CO3. The remaining gas stream should contain the POC. This stream is then combusted, and the combustion products are sent to the detector.

# Total Nitrogen (TN)
[Under constuction]
