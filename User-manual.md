## Introduction
Linecraft is a tool for visualization and analysis of frequency response curves. It employs:
- Matplotlib for beautiful plots
- Qt for Python for a convenient user interface
- scipy for all the math
- pandas for the tabular operations
- sounddevice for the lovely beeps
## Scope
Linecraft accepts only real and positive numbers for frequency (x) axis. Values must be unique and sorted.

The amplitude axis (y) is considered linear. This means:
- Graph will show y axis in linear scale by default.
- The average of 88dB and 90dB will be calculated as 89dB.
