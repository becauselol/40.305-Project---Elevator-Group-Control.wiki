# Types of Outputs

The types of outputs available from the simulation are:
1. System Outputs
2. Passenger Outputs
3. Elevator Outputs

Outputs are made available by each cycle.

# Definition of Regenerative Cycle
The start of a cycle is defined as the moment all elevators initially become idle at their designated idle floor.

The simulation starts from this state as well, where all elevators are initially idle on their designated idle floor.

## System Outputs
For system outputs, the data provided is
- The start time of each cycle
    - `start_time`
- The end time of each cycle
    - `end_time`
- The duration of each cycle
    - `cycle_duration`: Difference between `end_time` and `start_time`

## Passenger Outputs
For each passenger we also are able to output the following results:

|Column|Description|
|---|---|
|`spawn_time`|Time passenger was spawned into the system|
|`source`|Floor that the passenger was spawned on|
|`dest`|Floor that the passenger wants to go to|
|`board_time`|Time passenger boarded the lift|
|`exit_time`|Time passenger left the system|
|`wait_time`|Difference between `board_time` and `spawn_time`|
|`lift_time`|Difference between `exit_time` and `board_time`|
|`sys_time`|Difference between `exit_time` and `spawn_time`|


## Elevator Outputs
For each elevator, we are also able to output the following results:

|Column|Description|
|---|---|
|`elevator_id`|The Id corresponding to the elevator|
|`start_time`|Start time of the state|
|`state`|The state the elevator was in from `start_time` to `end_time`|
|`end_time`|End time of the state|

There are a few states the elevator can be in

|State|Description|
|---|---|
|`Move.IDLE`|Idle State|
|`Move.UP`|Lift is moving UP|
|`Move.DOWN`|Lift is moving DOWN|
|`Move.WAIT`|Lift is waiting but not on the IDLE floor yet|
|`Move.WAIT_UPDATE`|Lift was recently triggered to move, was previously in IDLE/WAIT|
|`Move.MOVE_TO_IDLE`|Lift is currently moving to the idle floor|

# Calculations for Experiment Outputs
Given the objectives of the simulation, we detail how we calculate our objective statistics as follows.

As mentioned earlier, cycles start the moment all elevators initially become idle at their designated idle floor.

For example, if the elevators 1 and 2 are idle, the moment elevator 3 becomes idle, a new cycle will start.

## Average Wait Time per Passenger
Following the regenerative method for analysing output, the average wait time per passenger is calculated as follows

$$
\text{Steady State Average} = \frac{\mathbb{E}[W]}{\mathbb{E}[P]}
$$

Where 
- $W$ is the random variable of the total wait time in a cycle
- $P$ is the random variable of the total number of passengers in a cycle

$W_i$ for $W$ in cycle $i$ is calculated as follows:

$$
W_i = \sum_{j \in \text{all passengers in cycle i}} W_{ij}
$$

Where $W_{ij}$ is the wait time experienced by customer $j$ that is in cycle $i$.

## Percentage of Idle Time per Elevators
Following the regenerative method for analysing output, the percentage of idle time per elevator is calculated as follows

$$
\text{Steady State Average} = \frac{1}{\text{Number of Elevators}}\frac{\mathbb{E}[T]}{\mathbb{E}[C]}
$$

Where 
- $T$ is the random variable of the total amount of time spent in `Move.IDLE` by all the elevators in a cycle.
- $C$ is the random variable of the cycle duration

$T_i$ for $T$ in cycle $i$ is calculated as follows:

$$
T_i = \sum_{j \in \text{Elevators}} T_{ij}
$$

Where $T_{ij}$ is the total amount of idle time experienced by elevator $j$ that in cycle $i$.

