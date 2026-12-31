# Ultrasound calibration script

This script finds how strong an ultrasound signal is at each point in a scan. I wrote it for a water tank rig I built in the Sia Lab at Columbia, which maps where a focused ultrasound transducer's pressure peaks.

![Signal strength at 25 positions](images/hifu-focal-map.png)

## How it works

1. Reads a folder of oscilloscope recordings (CSV)
2. Filters out everything far from the 1.1 MHz signal
3. Measures the height of the wave
4. Ignores any reading less than 4 times the noise
5. Saves the results as a CSV and an Excel file

## How to run it

1. Open the notebook in Google Colab.
2. Set `DATA_DIR` to your folder of recordings.
3. Set `F0` if your signal isn't 1.1 MHz.
4. Run all the cells.

If the file names include positions, like `x1_y2.csv`, the Excel file also gets a grid.
