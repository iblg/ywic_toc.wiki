When the instrument has finished running, your data table will likely look like this:

<img width="640" height="347" alt="10" src="https://github.com/user-attachments/assets/a7c647b9-173c-4752-8205-4cd725a8d87d" />

If you used a calibration curve, the result column will give a concentration. If you did not, it will report `0.00 mg/L` for every sample.

> ** Note: I strongly recommend manually inspecting your peaks, not just accepting these values, especially if you are measuring < 10 mg/L carbon or >100 mg/L carbon! See FAQs for more details.**

To manually inspect peaks, select one row by clicking on its index on the left (A in the photo below), then the button in the top right with the peaks illustration (B in the photo below).

<img width="640" height="347" alt="11" src="https://github.com/user-attachments/assets/db178c7a-59b8-4ace-8be6-a776d1c2cbf5" />

A new window will open, with a plot and a table below it. 

The plot will likely show one peak. To inspect the other peaks, click on the button in the top left with three peaks (circled in the photo below).

* [If the plot apparently shows nothing] The plot is not zoomed in enough. Right-click anywhere on the plot, and select `Auto-adjust > Auto-zoom-XY`. Your peaks should now appear. You can also zoom in by left-clicking and dragging.

<img width="640" height="347" alt="12" src="https://github.com/user-attachments/assets/80efa11b-ffd9-441a-9d67-4cd3651ffb52" />

To get your area, enter the value under `Mean Area` into your lab notebook. To get the uncertainty on the measurement, enter `SD Area` (the standard deviation of the area). Note that if there are any rows with an `E` under `Excluded`, they were not included in the average or standard deviation, because they disagreed with the other results.

Common failure mode: If your samples were too concentrated, the detector may have maxed out. Those peaks look like this:

<img width="640" height="347" alt="13" src="https://github.com/user-attachments/assets/5b34dd1b-d141-4b5f-b921-e0c99f1fbecf" />

In that case, dilute your samples and run them again. Note, however, that the software still reported an erroneous value under TC. This is why you need to always check your peaks.

