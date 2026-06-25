# ns-3 Wi-Fi Ad-Hoc Network Simulations

This repository contains [ns-3](https://www.nsnam.org) (version 3-dev), a discrete-event network simulator, configured with custom simulation scripts for studying Wi-Fi ad-hoc network performance — specifically rate adaptation algorithms and the effect of RTS/CTS on collision rates and throughput.

## Custom Simulations

### Lab 5 — 5×5 Wi-Fi Grid (`scratch/star/`, `scratch/lab5/`)

Sets up a 25-node Wi-Fi ad-hoc network arranged in a 5×5 grid with OLSR routing. Multiple UDP flows are launched at staggered start times across the grid, and ns-3 FlowMonitor collects per-flow throughput statistics. MAC/PHY drop callbacks count collisions at each node.

Key experiments:
- Throughput and packet drop rate with and without RTS/CTS
- Comparison of rate adaptation managers: `IdealWifiManager`, `CaraWifiManager`, `AarfWifiManager`, and a custom Hybrid manager

### Moving Star (`scratch/movingStar/`, `scratch/movingStar2/`)

A star topology where one node moves along a circular path around the center. Measures how throughput degrades as distance increases under different rate adaptation strategies (Ideal, CARA, AARF, Hybrid/VAN).

## Results

Simulation output (throughput over time) is written to `results/` as `.dat` data files and `.png` Gnuplot graphs.

## Building

```bash
./waf configure --enable-examples
./waf
```

## Running a Simulation

```bash
# Lab 5 grid experiment
./waf --run "star"

# Moving star experiment
./waf --run "movingStar"
```

## Dependencies

- A C++ compiler (GCC or Clang)
- Python 2.7+ (for waf)
- Gnuplot (for generating `.png` output graphs)

See the [ns-3 tutorial](https://www.nsnam.org/documentation/latest/) for full build and platform requirements.
