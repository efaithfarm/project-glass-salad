# SeedWatch

A Python project that simulates a sensor network sending readings to a central collector service; 
in this case, the data being tracked is from environmental sensors in greenhouses.
The sensors' data comes in to the system as a JSON file, which is parsed by the system and 
goes through a series of functions to determine whether each reading is "fresh" - i.e. the data
is newer than or equal to the targeted threshold, by default set at one hour (which is 
configurable through the --threshold parameter; it need only be a non-negative integer). 
The data that goes through the system produces a report text file summarizing 
the "freshness" of each sensor's data.

## Getting Started

Ensure that you have the `requests` library installed. It can be installed via pip:

```bash
python3 -m pip install requests
```

Next, you'll need to start an HTTP server, on port 8080. Make sure you're running the command from the project directory, and then leave the server running while using SeedWatch. Here's the command:

```bash
python3 -m http.server 8080
```

With the HTTP server running on port 8080, open another terminal in the same directory, then use the command:

```bash
python3 sensor_output_collector.py
```

The application checks the values given in sample_sensor_data.json, prints the results to the terminal, and also saves a report in `seedwatch_report.txt`.

To use a different freshness threshold than the default 60 minutes (90 minutes in this example):

```bash
python3 sensor_output_collector.py --threshold 90
```

To display the available command-line options:

```bash
python3 sensor_output_collector.py --help
```

## Sample Output

```
SeedWatch Sensor Report
-----------------------
Sensors checked: 3
Fresh: 2
Stale: 1
Future: 0
```

Note: "Future" is a category that should only contain readings taken from greenhouses in the Time Vortex; such readings should be taken with caution.

Note 2: The input data is a JSON file, and SeedWatch will filter out all but the newest valid reading on a particular sensor to avoid counting the same sensor more than once.

## Regression Testing Suite

SeedWatch includes a suite of regression tests (using Python's built-in `unittest` framework) to verify expected behavior. To run the test suite, use this command:

```bash
python3 -m unittest test_sensor_collector
```

The test suite contains tests covering a variety of situations:
- Checks for multiple readings for a single sensor
- Checks for malformed or incorrectly-typed input data
- Checks for an empty input file or empty collection object in the input file
- Checks input data for missing required elements
- Checks to make sure "freshness" thresholds are being applied properly
- Checks formation of data summary and report file 
