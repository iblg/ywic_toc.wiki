## Make a new calibration procedure

Any molecule with organic carbon can be used as a calibrant. However, it is recommended to use these for calibration:
1) [NPOC and TOC] Potassium hydrogen phthalate. We have 100 g of this salt in the cabinet below the TOC instrument.
2) [IC] Sodium carbonate or sodium bicarbonate.
3) [TN] Sodium nitrate.
4) Whatever molecule you are measuring. This is an alternative -- if you want to make sure there are no matrix effects, matching the calibrant to your experimental mixtures is a good idea.

To create a calibration curve, click on the `Cal. curve` tab on the left of the `LabSolutions` window. Click `New`. If you are doing POC analysis, make sure to select `poc_trial` as the system. If you are doing other kinds of analysis, select `TOC - L` as the system. Click `Next`.

On the next page, select `Normal`. If you want to have the machine dilute your samples (using dilution water, make sure the check box marked `Use dilution from standard solution` is checked. If you have made your dilutions yourself, do not check this box. Click `Next`.

Select your type of analysis (NPOC, TC, IC, etc). Click `Next`.

Add calibration points. The concentration (in mg carbon/L) should be entered just below `Cal. point`. Select no. injections to be the same as in your desired method.

> **Note: The numbers here represent the minimum and maximum number of injections it will perform. By default it is `2/3`. This means it will perform two measurements, and if they are similar enough, it will move on. If one is bigger than the others, it will perform a third measurement, keeping the two that agree most closely. Doing more injections improves the quality of your data but takes more time. Also, if your method is not a multi-injection method, doing more measurements will require more sample*.*


Click `Next`.

Set your integration and coefficient of variance parameters.

Click `Finish`. Your calibration curve will be saved as a `.cals` file (`.cals` stands for **cal**ibration curve **s**etting).

## Use an existing calibration procedure in your sample table
To insert this calibration curve into your sample table, right click on the index (numbers) column of your sample table. Click `Insert - cal. curve`. Select the 

