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
  - The strategy used by the agent to determine its actions
  - Basic uses a simple greedy algorithm that finds the next station with the highest immediate reward per trip time.
  - Smart uses a limited Monte Carlo tree search to estimate the best next station to earn the highest overall reward over the course of the excursion.


## Simulation Tab
The simulation tab sets general simulation parameters.

- `Warmup Time`
  - The amount of simulated time before the agent begins its excursion
  - Warmup time allows the stations to become more unbalanced and increases the overall rewards available.

- `Mode`
  - `Single Run`
    - Simulates the agent taking a single excursion.
    - If no static seed is used, a random seed will be generated.
  - `Batch`
    - Performs replications of the single excursion simulation using random seeds.

#### Batch Settings

- `Randomize Start/End Station`
  - If this box is checked, each replication uses random start and end stations. The currently selected start/end station settings in the agent tab are ignored.

- `Confidence Level`
  - The confidence level used to determine the margin of error for batch results.

- `Parallel Batch Size`
  - The number of replications to run as parallel processes. Batch simulations iteratively run parallel batches of this size until the target sample size or precision is reached (depending on Batch Mode).

- `Max Runtime`
  - If a simulation batch exceeds this runtime (in real time), the process will stop (regardless of other parameters).

- `Batch Mode`
  - `Fixed Sample Size`
    - The simulation batch will run the given number of replications (rounded up to the nearest multiple of the selected Parallel Batch Size).
  - `Precision Based`
    - The program progressively calculates the margin of error of results stats and the replications stop once one of the given margin of error thresholds is met.
    - `Min sample size`
      - The minimum number of samples before the program begins calculating margin of error. If this value is too low, the margins of error in the results will be inaccurate.



# Running the Simulation


# Viewing Results


# Managing files