# AIOps Log Analysis

A Python toolkit for exploring system logs and identifying anomalies. It includes
a simple error-spike analyzer and a more complete Isolation Forest-based log
analysis tool that produces terminal summaries, CSV reports, charts, and JSON
output.

## Features

- Parse timestamped system logs
- Detect anomalous log entries with `IsolationForest`
- Identify bursts of errors in 30-second windows
- Generate a full analysis CSV and an anomaly-only CSV
- Create log-level, severity, timeline, and anomaly charts
- Export summary metrics as JSON
- Display results in the terminal

## Repository Files

| File | Purpose |
| --- | --- |
| `aiops_log_analysis_advanced.py` | Recommended full analysis tool with CLI options and report generation |
| `simple_log_analysis.py` | Lightweight 30-second ERROR-spike and full-log analysis |
| `aiopsv2.py` | Experimental AIOps engine with metrics, prediction, and remediation |
| `system_logs.txt` | Example log input |
| `README.md` | Project documentation |

## Requirements

- Python 3.9 or later
- Python packages:
  - `pandas`
  - `numpy`
  - `scikit-learn`
  - `matplotlib`
  - `tabulate`
  - `colorama`

Install the dependencies:

```powershell
py -m pip install pandas numpy scikit-learn matplotlib tabulate colorama
```

## Log Format

The scripts expect one log entry per line:

```text
YYYY-MM-DD HH:MM:SS LEVEL message
```

Example:

```text
2026-06-27 10:00:36 ERROR API request received: POST /order
2026-06-27 10:01:09 CRITICAL Transaction rollback due to deadlock
```

Supported levels are `INFO`, `WARNING`, `ERROR`, and `CRITICAL`. Malformed lines
and invalid timestamps are skipped by the advanced analyzer.

## Quick Start

Run the advanced analyzer from the project directory:

```powershell
py aiops_log_analysis_advanced.py
```

This reads `system_logs.txt` and writes reports to `aiops_output/`.

### Custom Input and Output

```powershell
py aiops_log_analysis_advanced.py --input path\to\your.log --output path\to\results
```

### Run the Simple Analyzer

```powershell
py simple_log_analysis.py
```

The simple analyzer reports windows containing more than three `ERROR` entries
within a 30-second resampling window.

## Generated Output

The advanced analyzer creates:

| Output | Description |
| --- | --- |
| `full_log_analysis_<timestamp>.csv` | All valid parsed records with feature and anomaly fields |
| `anomalies_report_<timestamp>.csv` | Records classified as anomalies |
| `analysis_summary.json` | Totals, anomaly percentage, level counts, and model settings |
| `log_level_frequency.png` | Distribution of INFO, WARNING, ERROR, and CRITICAL entries |
| `anomaly_distribution.png` | Normal versus anomalous log count |
| `log_volume_timeline.png` | Hourly log volume |
| `severity_distribution.png` | Distribution of severity scores |
| `aiops_analysis.log` | Analysis activity and errors |

## How Anomaly Detection Works

The advanced analyzer assigns a score to each log using:

- Log level
- Message length
- Severity keywords

An `IsolationForest` model with 8% contamination then labels records as normal
or anomalous. Because the sample data and model settings are fixed, results are
deterministic for the same input.

## Experimental Engine

`aiopsv2.py` extends the project with CPU, memory, and disk collection,
predictive CPU failure detection, incident correlation, and remediation actions.

> [!WARNING]
> `aiopsv2.py` contains Linux-specific commands and can automatically restart
> services or run Kubernetes scaling actions. Review it before execution and do
> not run it on a production system without explicit authorization and safeguards.

## Troubleshooting

**Missing package**

```powershell
py -m pip install --upgrade pandas numpy scikit-learn matplotlib tabulate colorama
```

**Input file not found**

Make sure the path is correct and relative paths are used from the project
directory.

**No valid log records**

Check that every entry follows `YYYY-MM-DD HH:MM:SS LEVEL message`.
