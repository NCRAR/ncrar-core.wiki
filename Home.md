# Existing packages

## Main packages of interest

* MNE-python - https://mne.tools. One of the best MEG/EEG analysis and visualization packages out there. Supports Biosemi BDF files.
* pyactivetwo - https://github.com/kuz/pyactivetwo/blob/master/pyactivetwo/pyactivetwo.py. @buranconsult reviewed this. This needs to be updated for Python 3 as well as integrate support for reading the AUX channels.
* psiexperiment - https://github.com/psiexperiment/psiexperiment - Written by @bburan that allows us to quickly assemble data-processing pipelines and online visualization. Has built-in support for handling various computations (e.g., filter delays, epoch extraction from a continuous stream, continuous online filtering with appropriate filter history, etc.). This is optimized for systems with low CPU and memory (had to make this work on some legacy hardware), but it works quite well.



## Other packages of interest

* biosemipy - https://github.com/igmmgi/biosemipy. Visualization of *.bdf files. Not sure we will have a strong use for this since it looks like Biosemi already provides some basic tools for reviewing and managing BDF files.
* pybdf - https://pythonhosted.org/pybdf/intro.html

http://opensoundcontrol.org/

https://forum.rme-audio.de/viewtopic.php?id=18177 - Information about OSC for TotalMix FX OSC.

# Types of experiments

## Any experiment that might make use of the Babyface

## Any experiment that might make use of the Biosemi

# Tasks for setting up Biosemi

## Output (i.e., stimulus)

* Use a cos^2 gated tone pip as the stimulus marker.
* Use C-Pod to communicate extra information that we cannot embed in a single pulse. (https://cedrus.com/support/xid/commands.htm)

## Input (i.e., recording)

Use ActiveTwo as the main acquisition software. ActiveTwo will serve as the main GUI for visualizing all channels, assessing signal quality, and saving the raw data for later analysis. ActiveTwo offers a TCP server that a custom-written visualization program can tap into for preparation of more sophisticated online plotting and analysis (e.g., event-related averages broken down by stimulus condition).

Strongly recommend that we just leverage existing third-party package, pyactivetwo (https://github.com/kuz/pyactivetwo) for the TCP server. We can easily fork and contribute changes back.

Also see https://osc4py3.readthedocs.io/en/latest/userdoc.html#what-is-osc4py3

### TCP packet details (if needed)

Each TCP packet has N bytes (the actual value which appears to be defined by some value set for "scroll step" in the ActiView). Every group of three bytes represents a sample (byte order is in little endian format). There are 42 channels and 8 samples per channel in the packet. Channels are interleaved such that S1C1,S1C2,...,S1C41,S2C1,... Convert the three byte groupings to a 32-bit integer by adding a zero as the least significant byte. The MSB of the resulting 32-bit integer is the sign bit (two's complement). 

As of 2011, only one client is supported. This may have changed. Right now there can be large delays (e.g., 100 ms) in receiving data via TCP. This should be acceptable for visualizing event-related averages, but is *not* acceptable for anything that requires real-time modification of the stimulus based on the EEG (I can't really think of anything that we would want to do along these lines). 

Some good TCP client code examples are available from the Biosemi website (C++, Java and Matlab; https://www.biosemi.com/download.htm). 

### Data processing and visualization (online only)

I have already written some fairly comprehensive online plotting widgest using PyQtGraph (https://github.com/psiexperiment/psiexperiment/blob/main/psi/data/plots.py) that we can easily incorporate to generate a variety of on-line plots. This will likely be the fastest way to get started. The main change needed will be to update the plotting widgets to handle multichannel support.

## Post-analysis

MNE-python is the gold standard in MEG/EEG data analysis. Unless there is a compelling reason to do so otherwise, we should make sure that the pipeline eventually feeds into MNE-python. It already supports the BDF format, but we need to research this tool a bit more to determine how we can introduce timing information (e.g., Stim A occurred at X, Y and Z seconds, Stim B occurred at S, T and U seconds, etc.).