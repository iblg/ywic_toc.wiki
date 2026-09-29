1. Turn on instrument:
* If LED on power button (front panel) is green, the instrument is on.
* If LED on power button is red, press the power button to turn it on.
* If LED is blank, the instrument power switch (right side of instrument) is in the off position. Flick it to the on position.
<img width="384" height="512" alt="IMG_6645" src="https://github.com/user-attachments/assets/c2993a17-4be9-405e-aaf1-c4eed42ebffe" />

2. Fill needle wash:
Fill the needle wash bottle with DI water (sufficient for your samples). The needle wash seems to consume about 30 mL/sample.
<img width="480" height="640" alt="IMG_6647" src="https://github.com/user-attachments/assets/cc9712b6-35a5-44ca-85bf-ae8ba9cc8a6e" />

3. Check acids and dilution water and refill if needed. 

The acids and dilution water (see photo below) are used to acidify and dilute samples during measurement. Acidification is important to manage dissolved inorganic carbon (See page on measurement principles for more details). These acid consumables are consumed very slowly. They only need to be refilled if they are close to being exhausted.

Dilution water is in the large, plastic bottle. If you wish, the machine can do a first, rough measurement and then auto-dilute your sample into the instrument's most sensitive range. The machine can also use this dilution water to dilute a single standard and create a calibration curve (saving you the need to pipet). If you do want to use the dilution feature, create a new method that includes auto-dilution. If using auto-dilution, it is probably best practice to empty and refill this bottle every time, or bring your own bottle of DI water (that has a compatible cap).

<img width="480" height="640" alt="IMG_6648" src="https://github.com/user-attachments/assets/d52b1479-b219-4006-a7d4-217e4768fd4d" />

> ** Note: If you use the existing DI dilution water bottle, the water is likely equilibrated with the atmosphere, meaning it will contain inorganic carbon. Keep this in mind in your data analysis.**

4. Check humidifier water level.

The humidifier is located inside the instrument. Simply open the entire front panel (just pull gently, it is magnetic). You should see the following:

<img width="480" height="640" alt="IMG_6649" src="https://github.com/user-attachments/assets/a7095b8a-49fc-466d-ae98-60e4f0c8d5bf" />

The humidifier (circled) needs to be refilled periodically to the "High" line. It is recommended to check it before running the instrument each time. To refill, remove the cap and use a goose-necked squeeze bottle of DI water to fill up to the "High" line.


5. Start `LabSolutions` software.
<img width="576" height="324" alt="01" src="https://github.com/user-attachments/assets/9012f7aa-c7ea-4123-8c74-6156c6a9fb33" />

6. A login window will appear. The user ID is `Admin`. There is no password. Hit enter or click OK to proceed.

4. A window with different instruments will appear. There is only one instrument (`GLVNQN3...`) so click on that.
<img width="525" height="329" alt="03" src="https://github.com/user-attachments/assets/3be02e39-cf4f-4662-9f41-f3c441024256" />

7. The software will open, displaying this screen:

<img width="640" height="347" alt="04" src="https://github.com/user-attachments/assets/e408cbb1-896b-4acb-9c42-bb89ab34cf8a" />

To do a measurement (using an existing method) you need to create a `Sample Table`. To do this, click `New`.

8. A window will appear:

<img width="640" height="347" alt="05" src="https://github.com/user-attachments/assets/7a80b9b4-8a26-4758-ae95-f4c8b5179507" />

* [If you are doing a POC measurement] Click  `System` and select `poc_test`
* [If you are doing any other kind of measurement, including NPOC] Click `System` and select `TOC-L`. This is the default value.

9. An empty sample table will appear.

10. Insert samples. 

a) Right-click on the `1.` digit on the table and select `Insert - Multiple Samples`. A window will appear.

<img width="640" height="347" alt="06" src="https://github.com/user-attachments/assets/26884367-4061-4286-a52c-e44c612606f5" />

b) Select the desired method.

c) Select the calibration curve (if desired). 

* [If you have a calibration curve] The instrument will output a list of concentration values in the sample table upon run completion.

> **Note: You should __always__ inspect your peaks, even if you use a calibration curve in `LabSolutions`. The reason is that the machine is very dumb in how it applies the calibration curve. It will not notify you if there are issues with your measurement (such as problems with signal to noise ratio, in the case of dilute samples, or detector saturation, in the case of concentrated samples).**

* [If you don't have a calibration curve] The instrument will not output a list of concentration values. Instead, you will get your concentration by looking at the peak areas, and correlating those with a calibration curve in another program, like Excel or Python on your own computer.

11. Your sample table will appear. It should look something like this:

<img width="640" height="347" alt="07" src="https://github.com/user-attachments/assets/db1b7e10-0f22-4853-917f-7022a061407a" />

You can put in sample names, if desired.

> **Note: If you are doing TC/IC measurements, you will have to repeat step 8 (sample insertion) twice: once to put in your TC samples, and once your IC samples. The screenshot just above this shows a table where Vials 1-5 will be measured twice: once for TC and once for IC.**

12. Connect to the instrument. Click `Connect` in the top right of the `LabSolutions` window.

* A screen will pop up, trying to establish a connection with the instrument.
> ** Note: The connection often cannot be established at this point. If this happens, try these things in order: (1) Simply click `Connect` again and see what happens. (2) Turn the instrument off and on again by hitting the power button. (3) Close and reopen `LabSolutions`. (4) Check cable connections. (5) Restart the computer.**


13. Click on `Monitor` in the top right of the `LabSolutions` software. This tracks the major instrument diagnostics:

* Baseline (NDIR detector) Position
* Baseline Fluctuation
* Baseline noise
* Supply gas pressure
* Carrier gas flow
* Furnace temperature
* Dehumidifier temperature
* NDIR temperature
* Sparge gas flow

At instrument startup, the furnace temperature is usually ~room temperature. It will take about 30 minutes for the furnace to warm up sufficiently. The baseline NDIR signal always starts off with a red X. If things are working well, it should settle down in a couple of minutes.

<img width="618" height="541" alt="08" src="https://github.com/user-attachments/assets/9e6907bf-4f72-4d7b-a766-2e9801d1af50" />

Usually, you should not need to touch any of the valves on the gas regulator, and the gas supply should be normal (150 mL/min) after a few minutes. If gas flow is abnormal past a few minutes, check the gas regulator:

<img width="480" height="640" alt="IMG_6646" src="https://github.com/user-attachments/assets/00ae4ef6-5340-46e3-a5f7-f768f936a34c" />

Both of the on/off valves should be wide open. Adjust the pressure regulating valve in the middle until the supply pressure is 45 psi. There is some lag in the gauge, so always return to check that the supply pressure is correct after waiting a minute.

There should still be pressure in the tank. If there is no pressure, change the gas cylinder (you can ask the superuser or lab manager to do this). 

12. Wait for the instrument to have all good diagnostics, then click `Start` in the top right of the `LabSolutions` window.

> ** Note: The instrument may throw an error saying it is already connected. If this happens, it is connected to another sample table that is still open in `LabSolutions`. To resolve, 
> * Close every other table (saving the table if there are any unsaved changes, of course). 
> * Eventually, you will find the table that is connected to the instrument -- the table will refuse to close.
> * Click `Connect` to disconnect from the table, then close that table.
> * Select your own table and click `Connect`**

13. The `Measurement Start` page will appear. Make sure to select `Shut Down Instrument` after measurement, unless there is a user who wants to use the instrument directly after you.
> ** Note: Important! Keeping the furnace on for a prolonged period (i.e., days) is not good! Please make sure you do not leave the furnace on for a long time!**

<img width="559" height="463" alt="09" src="https://github.com/user-attachments/assets/7a8e4ddd-e518-4c8f-a703-f41b3a05ec45" />

14. Click `Start`!