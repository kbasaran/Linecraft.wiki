# Introduction
Linecraft is a tool for visualization and statistical analysis of frequency response curves.

## Features
- Import curves from CSV files or clipboard
- Interpolation of curves into another array of frequencies 
- Calculation of mean and median response from a group of curves
- Calculation of interquartile range and detection of outliers in a group
- Sorting of curves based on their correlation to a reference curve (i.e. best fit to reference)
- Display of deviations from a reference curve (i.e. set a certain curve as y<sub>ref</sub>)

## Performance
Linecraft is tailored to stay responsive while working with relatively large number of curves (e.g. ~2000 curves with 200 points each). As the amount of data goes up, it will require more memory and act slower. To improve the performance, consider making your application window smaller and choosing a more basic Matplotlib style such as 'fast'. This will reduce the workload on graphing and reduce processing time.

## Scope
Linecraft accepts only real and positive numbers for frequency (horizontal) axis. Values must be unique and sorted.

The amplitude axis (vertical) is linear. This means e.g. the average of 88dB and 90dB will be calculated as 89dB.

# Installation
## Using Windows 64-bit Installer
1. Download the latest .msi installer from [releases](https://github.com/kbasaran/Linecraft/releases/latest)
2. Run installer and follow instructions

## Within an existing Python environment (Windows/Linux)
> Only tested with Python 3.11.5
```
pip install -r requirements.txt
python main.py
```

# Operation
## Import single curve from clipboard
Use the 'Import curve' button to import a single curve from the clipboard. The application will do verification to find the data in the clipboard.
- dB-lab data will be automatically recognized
- Tab or comma separated tables will be automatically parsed
  - The dimension with 'size=2' will be assumed to have a frequency and amplitude pair
    - If both dimensions are 'size=2', columns will be assumed to have frequency and amplitude pair
  - The number of tabs in the data will be counted. If more than one, delimiter will be assumed as tab. Otherwise comma will be sought.
  - Decimal separator must be a dot.

## Import multiple curves from a CSV file
When 'Import table' button is clicked the application will show a dialog for import settings. The user is expected to provide the correct settings to define the import data.
![](/images/sc_table_import.png)
### Layout type
Choose how your table is laid out.
- If column labels (i.e. headers) list the frequencies, choose 'headers are frequencies'.

| - | p1 | p2 | p3 | p4 | p5 | p6 |
| --- | --- | --- | --- | --- | --- | --- |
| frequency | 100 | 200 | 400 | 800 | 1600 | 3200 |
| amplitude | 80 | 85 | 84 | 84 | 86 | 85 |

- If row labels (i.e. indexes) list the frequencies, choose 'headers are names'.

| name | frequency | amplitude |
| --- | --- | --- |
| p1 | 100 | 80 |
| p2 | 200 | 85 |
| p3 | 400 | 84 |
| p4 | 800 | 84 |
| p5 | 1600 | 86 |


### Line number of indexes
If the data has additional lines before the line with headers, use this value to define the line number with the headers. E.g. in below example, the line number of headers need to be set to '2', where the header names are.

| A row with useless data | | |
| --- | --- | --- |
| Another row with useless data | | |
| name | frequency | amplitude |
| p1 | 100 | 80 |
| p2 | 200 | 85 |
| p3 | 400 | 84 |
| p4 | 800 | 84 |
| p5 | 1600 | 86 |
| p6 | 3200 | 85 |

## Under the hood
It employs:
- Matplotlib for plots
- Qt for Python for user interface
- scipy for all the math
- pandas for tabular operations
- sounddevice for the beeps