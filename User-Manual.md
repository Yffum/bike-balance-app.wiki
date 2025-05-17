# Setup
The core simulation of Bike Balance runs in Python 3.10+ and relies on NumPy and SciPy. If you're not sure whether you have NumPy and SciPy installed, you can try running the simulation and a pop-up window will inform you if a package is missing.

If the simulation fails to launch entirely, try setting the Python interpreter to the direct path of your Python installation:
- Open the `Settings` tab near the top right corner of the window.
- Type in or paste the path to your Python installation, e.g., "C:/Users/<user>/AppData/Local/Programs/Python/Python311/python.exe" and press return.

# Parameters
Simulation parameters can be adjusted prior to running the simulation using the Agent, Simulation, and Station tabs, as well as the map.

## Agent Tab
The agent tab sets parameters related to the agent rebalancing bike stations.

- `Start Station`
  - The index of the station at which the agent begins its excursion

- `End Station`
  - The index of the station at which the agent ends its excursion

- `Excursion Time`
  - The length of time within the simulation before the agent should arrive at the End Station.

- `Agent Mode`
  - Determines the strategy used by the agent
  - Basic uses a simple greedy algorithm that finds the next station with the highest immediate reward per trip time.
  - Smart uses a limited Monte Carlo tree search to estimate the best next station to earn the highest overall reward over the course of the excursion.


## Simulation Tab
The simulation tab sets general simulation parameters.

- `Warmup Time`
  -


# Running the Simulation


# Viewing Results


# Managing files