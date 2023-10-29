# Introduction
Linecraft is a tool for visualization and statistical analysis of frequency response curves. It is tailored to provide a responsive interface even working with relatively large number of curves.

## Scope
Linecraft accepts only real and positive numbers for frequency (x) axis. Values must be unique and sorted.

The amplitude axis (y) is linear. This means:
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