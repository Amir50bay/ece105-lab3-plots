# ECE 105 Lab 3 — Sensor Data Visualization

Synthetic temperature sensor data generated with NumPy and visualized
using matplotlib. Produces three publication-quality plots: scatter,
histogram, and box plot.

## Installation

```bash
conda activate ece105
conda install numpy matplotlib
```

## Usage

```bash
python generate_plots.py
```

This saves `sensor_analysis.png` in the current directory.

## Example Output

The script generates three subplots:
- **Scatter plot** — temperature readings from both sensors over time
- **Histogram** — overlaid distributions with mean markers
- **Box plot** — side-by-side comparison with overall mean line

## AI Tools Used

GitHub Copilot CLI was used to assist with code generation throughout
this lab. All prompts followed the "explain first" pattern — intent
comments were written before prompting the AI. Every line of generated
code was reviewed and understood before use.