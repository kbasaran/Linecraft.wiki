# Introduction
Linecraft is a tool for visualization and statistical analysis of frequency response curves. It is tailored to provide a responsive interface even working with relatively large number of curves.

## Under the hood
It employs:
- Matplotlib for plots
- Qt for Python for user interface
- scipy for all the math
- pandas for tabular operations
- sounddevice for the beeps

## Scope
Linecraft accepts only real and positive numbers for frequency (x) axis. Values must be unique and sorted.

The amplitude axis (y) is considered linear. This means:
- Graph will show y axis in linear scale by default.
- The average of 88dB and 90dB will be calculated as 89dB.

## Installation
Go to latest release and download the installer file with .msi extension. Run it on your Windows computer to install.

If you have an earlier version installed, you need to remove it before installing a newer version.

# Operation
## Import single curve from clipboard
Import curve button