# Introduction
Linecraft is a tool for visualization and statistical analysis of frequency response curves. It can import frequency response curves from .csv files, spreadsheets and dB-lab. It allows plotting of the curves using Matplotlib library. 

## Features
- Curve imports from clipboard or csv files
- Interpolation of curves into new frequency points
- Calculation of mean and median response from a group of curves
- Calculation of interquartile range and detection of outliers in a group
- Sorting of curves based on their correlation to a reference curve (i.e. best fit to reference)
- Display of deviations from a reference curve (i.e. set a certain curve as y<sub>ref</sub>)

## Performance
Linecraft is tailored to stay responsive while working with relatively large number of curves (e.g. ~2000 curves with 200 points each). As the amount of data goes up, it will require more memory and act slower. To improve the performance, consider making your application window smaller and choosing a more basic Matplotlib style such as 'fast'. This will reduce the workload on graphing which normally takes most of the processing time.

## Scope
Linecraft accepts only real and positive numbers for frequency (horizontal) axis. Values must be unique and sorted.

The amplitude axis (vertical) is linear. This means:
- The average of 88dB and 90dB will be calculated as 89dB.

## Features
See the README file in the repository for a list of features.

## Installation
See the README file in the repository for installation instructions.

# Operation
## Import single curve from clipboard
Import curve button


## Under the hood
It employs:
- Matplotlib for plots
- Qt for Python for user interface
- scipy for all the math
- pandas for tabular operations
- sounddevice for the beeps