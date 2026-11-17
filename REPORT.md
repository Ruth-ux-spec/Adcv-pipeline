# Automated Data Cleaning and Validation System: Final Report

## Goal
Build a system that profiles, cleans and validates a messy dataset of Spotify artist data, and runs the whole process with one command.

## What I built
| Module | What it does | Main outputs |
|---|---|---|
| 1. Profiling | Reads every column as text, finds missing values, number formats, outliers and rule problems | profiling_report.json, 3 charts |
| 2. Cleaning | Fixes numbers, years, text labels, junk rows, fuzzy duplicates and missing total streams; scores data quality before and after | cleaned_data.csv, cleaning_log.json |
| 3. Validation | Checks 6 rules, flags unusual values (IQR rule), computes a health score | validation_report.json |
| 4. Automation | One command (python pipeline.py) with a settings file, logging, exit codes, requirements.txt and a Dockerfile | pipeline.log |

## Results
- Rows: 121 before cleaning, 106 after (junk rows and duplicate artists removed).
- Data quality score: 89.67 before, 98.43 after.
- Validation: PASS. Health score 98.08 (rules 100, completeness 95.28, anomalies 97.48).
- Unusual values flagged: Drake, Taylor Swift and Bad Bunny have far more streams than the rest. They are unusual, not errors.
- Tests: 23 automated tests pass.
- The full pipeline runs in about 1.3 seconds.

## Decisions and judgment calls
- All columns are read as text first, so no bad value is silently changed by the file reader.
- When two duplicate rows disagree on total streams by more than 10 percent, I keep the larger value and write both values to the log for a person to review. This is an assumption, not a proven fact.
- Missing total streams are filled with lead plus feature streams, then the genre median, then the overall median.
- Missing values such as an unknown debut year are left empty on purpose, because inventing them would be worse than leaving a gap. This is why completeness is 95.28 and not 100.

## Limitations
- The IQR outlier rule works poorly on skewed data: the lower limit is negative, so very small values can never be flagged.
- Fuzzy duplicate matching uses a similarity threshold of 0.88, which was chosen by checking the results by hand and may need changing for other data.
- The Dockerfile was written but not built on my computer, because Docker was not installed.
- The system was tested on one dataset only.

## What I learned
- Check the data before changing it, and write down every change in a log.
- Test the checks themselves: a validator that never fails is only trustworthy once it has been shown to catch deliberately bad data.
- Small functions with tests are much easier to fix and explain than one long script.
- Automation (one command, a settings file and a log) is what turns a notebook into something other people can run.

## How to run
Install the packages with pip install -r requirements.txt, then run python pipeline.py. Results appear in the outputs folder.
