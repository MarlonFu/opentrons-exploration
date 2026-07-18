# Opentrons Exploration

## Introduction
A sandbox for exploring [Opentrons](https://opentrons.com/ai), used to get hands-on with writing,
simulating, and troubleshooting lab automation protocols ahead of the Zeon Systems AI for Science
World Models Hackathon. The goal isn't Opentrons itself, but building intuition for a recurring
pattern: **plan → execute → measure → detect anomalies** — and for the failure modes that a
protocol simulator can (and can't) catch on its own.

## What is Opentrons?
Opentrons is a lab automation platform for programmable liquid handling. Protocols are written as
plain Python scripts against their [Python API](https://docs.opentrons.com/python-api/#__tabbed_1_1),
and can be run against a local simulator (`opentrons_simulate`, or `get_protocol_api` in a notebook)
before ever touching real hardware. The simulator validates that a protocol is *mechanically*
executable (tip loaded, volumes in range, wells exist) — it has no concept of the actual chemistry
or biology involved, so it won't catch logic bugs in what the protocol is supposed to accomplish.

## Usage
1. Activate the virtual environment: ```source venv/bin/activate```
2. Install dependencies (first time only): ```pip install -r requirements.txt```
3. Start the Jupyter server: ```jupyter lab```


## Experiments
1. `serial_dilution_toy.ipynb` — a toy 1:2 serial dilution across a row of wells. Runs an
  intentionally broken protocol alongside a corrected one, models the resulting concentrations from
  each's actual transfer history, and uses a simulated "camera" reading to detect the broken version's
  anomaly. Includes notes on what the toy model does and doesn't capture.