Requires Python >= 3.10

Firstly, create a new virtual environment and activate it:

```shell
python -m venv venv
./venv/Scripts/activate
```

and install the requirements:

```shell
pip install -r requirements.txt
```

## Running the simulation

To run the simulation, simply run 

```shell
python main.py
```

from the root project folder

If you would like to produce the experiment results, run

```shell
python main_experiment_fil.py
```

However, do note that it will take 30 minutes to run all combinations

## Modifying the Simulation

In the `main.py` file, we can modify the parameters to set the various inputs and policies for the simulation

For more details about how to modify and what each condition is set based on, please refer to other sections of the Wiki.

The params sets the overall parameters of the simulation
```python
params = {
        "seed": 1,
        "num_floors": 6,
        "num_elevators": 3,
        "simulation_duration": 72000
        }
```
For other Inputs:
```python
"""
Controller Policies can be set to
- Random
- Zoning
- Nearest
"""
chosen_policy = "Nearest"

"""
Arrival Pattern can be set to
- Uniform
- Ground Heavy
"""
chosen_arrival_pattern = "Ground Heavy"

"""
For Idle Floor configurations
Make sure the length of the array is equal to the number of elevators
And check that each value is between the floors 1 to the number of floors
"""
idle_floor_configuration = [3, 3, 3]
```

Further fine tuned configurations are as below for Zoning
```python
zoning_params = {
        "zones": {
                1: [1, 2],
                2: [3, 4],
                3: [5, 6]
            }
        }
```

and for arrival patterns
```python
uniform_arrival_args = {
        "num_floors": params["num_floors"],
        "total_arrival_rate": 0.6
        }

ground_heavy_args = {
        "num_floors": params["num_floors"],
        "total_arrival_rate": 0.6,
        "ground_percentage": 0.35
        }
```



