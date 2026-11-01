# SeedWatch

A Python project that simulates a sensor network sending readings to a central collector service; 
in this case, the data being tracked is from environmental sensors in greenhouses.
The sensors' data comes in to the system as a JSON file, which is parsed by the system and 
goes through a series of functions to determine whether each reading is "fresh" - i.e. the data
is less than an hour old. The data that goes through the system 
produces a report text file summarizing the "freshness" of each sensor's data.
