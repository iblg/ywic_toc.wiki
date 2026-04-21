1. Turn on instrument:
* If LED on power button (front panel) is green, the instrument is on.
* If LED on power button is yellow, press the power button to turn it on.
* If LED is blank, the instrument power switch (right side of instrument) is in the off position. Flick it to the on position.
<img width="384" height="512" alt="IMG_6645" src="https://github.com/user-attachments/assets/c2993a17-4be9-405e-aaf1-c4eed42ebffe" />

2. Start `LabSolutions` software.
<img width="576" height="324" alt="01" src="https://github.com/user-attachments/assets/9012f7aa-c7ea-4123-8c74-6156c6a9fb33" />

3. A login window will appear. The user ID is `Admin`. There is no password. Hit enter or click OK to proceed.

4. A window with different instruments will appear. There is only one instrument (`GLVNQN3...`) so click on that.
<img width="525" height="329" alt="03" src="https://github.com/user-attachments/assets/3be02e39-cf4f-4662-9f41-f3c441024256" />

5. The software will open, displaying this screen:

<img width="640" height="347" alt="04" src="https://github.com/user-attachments/assets/e408cbb1-896b-4acb-9c42-bb89ab34cf8a" />

To do a measurement (using an existing method) you need to create a `Sample Table`. To do this, click `New`.

6. A window will appear:

<img width="640" height="347" alt="05" src="https://github.com/user-attachments/assets/7a80b9b4-8a26-4758-ae95-f4c8b5179507" />

* [If you are doing a POC measurement] Click  `System` and select `poc_test`
* [If you are doing any other kind of measurement] Click `System` and select `TOC-L`. This is the default value.

7. An empty sample table will appear.

8. Insert samples. 

a) Right-click on the `1.` digit on the table and select `Insert - Multiple Samples`. A window will appear.

<img width="640" height="347" alt="06" src="https://github.com/user-attachments/assets/26884367-4061-4286-a52c-e44c612606f5" />

b) Select the desired method.

c) Select the calibration curve (if desired). 

* [If you have a calibration curve] The instrument will output a list of concentration values in the sample table upon run completion.

> **Note: You should __always__ inspect your peaks, even if you use a calibration curve in `LabSolutions`. The reason is that the machine is very dumb in how it applies the calibration curve. It will not notify you if there are issues with your measurement (such as problems with signal to noise ratio, in the case of dilute samples, or detector saturation, in the case of concentrated samples).**

* [If you don't have a calibration curve] The instrument will not output a list of concentration values. Instead, you will get your concentration by looking at the peak areas, and correlating those with a calibration curve in another program, like Excel or Python on your own computer.

9. Your sample table will appear. It should look something like this:

<img width="640" height="347" alt="07" src="https://github.com/user-attachments/assets/db1b7e10-0f22-4853-917f-7022a061407a" />

You can put in sample names, if desired.

> **Note: If you are doing TC/IC measurements, you will have to repeat step 8 (sample insertion) twice: once to put in your TC samples, and once your IC samples. The screenshot just above this shows a table where Vials 1-5 will be measured twice: once for TC and once for IC.**