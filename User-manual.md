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
Linecraft is tailored to stay responsive while working with relatively large number of curves (e.g. ~2000 curves with 200 points each). As the amount of data goes up, it will require more memory and may feel unresponsive. To improve the performance, consider making your application window smaller and choosing a more basic Matplotlib style such as 'fast'. This will reduce the workload on graphing which costs most of the processing time.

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

# Usage
## Import single curve from clipboard
Use the 'Import curve' button to import a single curve from the clipboard. The application will do verification to check the data on the clipboard and attempt an import.
- dB-lab exports will automatically be recognized
- Tab or comma separated tables will be automatically parsed
  - The dimension with 'size=2' will be assumed to have the frequency-amplitude pair
    - If both dimensions are 'size=2', columns will be assumed to have frequency-amplitude pair
    - e.g.:
| 1000 | 2000 |
| --- | --- |
| 80 | 85 |

  - The total number of tabs in the data will be counted. If it is more than one, delimiter character will be assumed as tab. Otherwise comma will be used. (Excel uses tabs as default delimiter)
  - Decimal separator must be a dot.

## Import multiple curves
When 'Import table' button is clicked the application will show a dialog for import settings. The user is expected to provide the correct settings to define the import data. Afterwards, choose if you need to get the data from a CSV file or the clipboard.

![](https://github.com/kbasaran/Linecraft/blob/main/images/sc_table_import.png)
### Layout type
Choose how your table is laid out.

- If column labels (i.e. headers) list the frequencies, choose 'headers are frequencies'. Row indexes (A1, A2 etc.) will be used as names of the curves.

| name | 100 | 200 | 400 | 800 | 1600 |
| --- | --- | --- | --- | --- | --- |
| A1 | 80 | 85 | 84 | 84 | 86 |
| A2 | 82 | 85 | 82 | 84 | 86 |
| A3 | 83 | 85 | 83 | 85 | 86 |
| A4 | 82 | 85 | 82 | 84 | 85 |

> If there is no column with names, select 0. Application will generate a unique name for each curve.

- If row labels (i.e. indexes) list the frequencies, choose 'headers are names'. Headers (A1, A2 etc.) will be used as names of the curves.

| frequency | A1 | A2 | A3 | A4 |
| --- | --- | --- | --- | --- |
| 100 | 80 | 82 | 83 | 82 |
| 200 | 85 | 85 | 85 | 85 |
| 400 | 84 | 82 | 83 | 82 |
| 800 | 84 | 84 | 85 | 84 |
| 1600 | 86 | 86 | 86 | 85 |

> If there is no row with names, select 0. Application will generate a unique name for each curve.

### Line number of headers
Use this value to define the line number which contains the headers. E.g. in below example the line number of headers need to be set to 3 since the table starts with 2 rows of irrelevant data.

| A row with irrelevant data | | | | |
| --- | --- | --- | --- | --- |
| Another row with irrelevant data | | | | |
| frequency | A1 | A2 | A3 | A4 |
| 100 | 80 | 82 | 83 | 82 |
| 200 | 85 | 85 | 85 | 85 |
| 400 | 84 | 82 | 83 | 82 |
| 800 | 84 | 84 | 85 | 84 |
| 1600 | 86 | 86 | 86 | 85 |

### Column number of indexes
Use this value to define the column number with the indexes. E.g. in below example the column number of indexes need to be set to 2 so as to skip the first empty column.

| | frequency | A1 | A2 | A3 | A4 |
| --- | --- | --- | --- | --- | --- |
| | 100 | 80 | 82 | 83 | 82 |
| | 200 | 85 | 85 | 85 | 85 |
| | 400 | 84 | 82 | 83 | 82 |
| | 800 | 84 | 84 | 85 | 84 |
| | 1600 | 86 | 86 | 86 | 85 |

### Delimiter
Choose the delimiter that separates the data of each column in the comma separated file. Please note Excel clipboard exports will use tab as delimiter while a CSV file usually employs a comma. For more information check [here](https://en.wikipedia.org/wiki/Comma-separated_values).
### Decimal separator
Select the character that is used as decimal separator. Most commonly a dot is used.

## Under the hood
It employs:
- Matplotlib for plots
- Qt for Python for user interface
- scipy for all the math
- pandas for tabular operations
- sounddevice for the beeps