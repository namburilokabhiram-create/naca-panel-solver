# NACA 4-Digit Airfoil Generator and Panel Solver

Generates NACA 4-digit airfoil coordinates and computes
Cp and Cl using a linear-strength vortex panel method
(Kuethe and Chow) with the Kutta condition.

## How to run
Open the notebook in Google Colab and run the cells
from top to bottom.

## Files
- naca0012.csv, naca2412.csv, naca4415.csv: coordinates
- cl_results.csv: Cl from -4 to 12 degrees

## Limitations
Inviscid and incompressible: no drag or stall prediction.
