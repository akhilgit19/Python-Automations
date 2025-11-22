# Python-Automations


Resource Usage Trends
-----------------------


Objective
You are monitoring a server's performance and need to analyze resource usage trends. Implement the calculate_resource_trends function to process CPU and memory samples over a specified window starting from a given index.


So imagine you're monitoring your computer's performance, right? You have these measurements of CPU usage (like 30%, 45%, 60%) and memory usage (2048MB, 2560MB, etc.) taken at different times.


Lets take a test case with Input:3, 0 and Output:[45,2560] In this test case, what we're doing is looking at just the first 3 measurements (that's the "window_size = 3") starting from the very beginning (that's the "start_idx = 0").


When we grab those first 3 CPU readings (30%, 45%, and 60%), and calculate their average, we get 45% - that's just (30+45+60)÷3. And when we do the same for the first 3 memory readings (2048MB, 2560MB, and 3072MB), we get an average of 2560MB.


The function packages these two averages into a nice little list: [45, 2560]. Basically, it's telling you "over this time period, your computer was using about 45% CPU and 2560MB of memory on average."


It's kind of like if you were checking your utility bills - instead of looking at every day's usage, you might look at the average for a week or month to get a general sense of consumption. That's what this function is doing - giving you the trend over a specific window of time.


cpu_samples [30, 45, 60, 35, 25, 40, 55, 30, 45, 50] memory_samples `2048, 2560, 3072, 2304, 1792, 2816, 3328, 2048, 2560, 2816]

Code
import numpy as np

class MockSystem:
    def __init__(self):
        self.cpu_samples = np.array([30, 45, 60, 35, 25, 40, 55, 30, 45, 50])
        self.memory_samples = np.array([2048, 2560, 3072, 2304, 1792, 2816, 3328, 2048, 2560, 2816])
    
    def get_samples(self, start_idx, window_size):
        if start_idx + window_size <= len(self.cpu_samples):
            return (
                self.cpu_samples[start_idx:start_idx + window_size],
                self.memory_samples[start_idx:start_idx + window_size]
            )
        return None

# The code above is already included you need to wirte only function that is shown below

def calculate_resource_trends(window_size: int, start_idx: int) -> list:
    # your code here
Additional information
Input Parameters:

window_size: An integer representing the number of consecutive samples to consider for the analysis.
start_idx: An integer representing the starting index from which to begin the window.
Function Behavior:

Retrieve the CPU and memory samples using the get_samples method of MockSystem.
Calculate the average CPU usage and average memory usage within the specified window.
Return a list containing the average CPU usage and average memory usage, in that order.
Return Value:

A list of two floats: [average_cpu_usage, average_memory_usage]
Constraints:

1 <= window_size <= 10
0 <= start_idx <= 9
The window defined by start_idx and window_size must not exceed the length of the sample arrays.
Clarifications:

If the window exceeds the available samples, the function should return an empty list.
The averages should be rounded to two decimal places.
Examples
Example 1:
Input: 3, 0
Output: [45,2560]
Example 2:
Input: 4, 2
Output: [40,2496]
Example 3:
Input: 5, 5
Output: [44,2713.6]
Example 4:
Input: 3, 8
Output: [0,0]


import numpy as np

class MockSystem:
    def __init__(self):
        self.cpu_samples = np.array([30, 45, 60, 35, 25, 40, 55, 30, 45, 50])
        self.memory_samples = np.array([2048, 2560, 3072, 2304, 1792, 2816, 3328, 2048, 2560, 2816])
    
    def get_samples(self, start_idx, window_size):
        if start_idx + window_size <= len(self.cpu_samples):
            return (
                self.cpu_samples[start_idx:start_idx + window_size],
                self.memory_samples[start_idx:start_idx + window_size]
            )
        return None


def calculate_resource_trends(window_size: int, start_idx: int) -> list:
    system = MockSystem()

    samples = system.get_samples(start_idx, window_size)

    # If window is invalid, return [0,0]
    if samples is None:
        return [0, 0]

    cpu_samples, mem_samples = samples
    
    avg_cpu = round(np.mean(cpu_samples), 2)
    avg_mem = round(np.mean(mem_samples), 2)

    return [avg_cpu, avg_mem]
