# ECE 105 Lab 3 — Sensor Data Visualizations

Generates publication-quality plots of synthetic temperature sensor data using NumPy and matplotlib.

## Installation

```bash
mamba activate ece105
mamba install numpy matplotlib -y
```

## Usage

```bash
python generate_plots.py
```

Produces `sensor_analysis.png` with three subplots: a scatter plot of readings over time, an overlaid histogram of both sensor distributions, and a side-by-side box plot.

## Output

- **Scatter plot:** Temperature vs time for Sensor A and Sensor B
- **Histogram:** Overlapping distributions with mean lines
- **Box plot:** Side-by-side comparison with overall mean

## AI Tools Used

I used GitHub Copilot and Claude (Anthropic) to assist with code generation. I provided intent comments describing what each function should do, reviewed all generated code for correctness, and made adjustments as needed. All code in this repository has been read and understood by me.
