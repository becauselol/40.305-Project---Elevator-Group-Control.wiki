# Elevator Group Set-Up
The simulation has parameters that are setup to be similar to the SUTD elevators in Building 1 and 2.

## Number of Elevators
The group control system handles only 3 elevators.

## Number of Floors
There will be 6 floors for the system to consider.

## Calling of Elevators
Floors can also be selected by passengers inside the elevator

### External 
Elevators can be called from passengers arriving outside the elevator.
Passengers are able to indicate if they are moving up or down from this button.

### Internal
Once passengers board, they are able to indicate which floor they want to move towards

## Other Assumptions and Settings
- Once elevators start moving towards their idle floor, they are not able to be called
- Elevators take 1 unit of time to move from one floor to another
- Elevators will always open their doors for 0.5 units of time at each floor
- After, the Elevator has fulfilled all its assigned calls, it will wait for 1 unit of time at the floor they reached before starting their movement to their configured idle floor
- Elevators have infinite capacity
- People boarding and alighting the elevator is an instantaneous action
- After an elevator reaches a floor, passengers immediately alight
- Passengers board the elevator just before the elevator closes its doors

# Type of Simulation
For this simulation, we will be using the Discrete Event Simulation framework to simulate the system's operations.

This was chosen to allow for finegrained time-stamps in the simulation

The overall simulation is run by an event queue and events are processes one by one.

Each event is a class that will run various operations. Details about each event is shown in the repository.

## Simulation Logic Flow
The Event Graph is as shown below:

[[/images/elevator_event_graph.png|event graph]]

A brief description and outline of the simulation's event graph is as below:

### Passenger Arrivals
The main event driving the whole simulation is the passenger arrivals. Only when passengers arrive, then we trigger elevators to move.

We do so by finding out which elevator is assigned to respond to the new passenger arrival and we trigger the elevator movement respectively.

### Elevator Movements
The elevator will then keep track of which floors it needs to stop at.
Thus, when it moves from one floor to the next, it will check whether anyone wants to get on/get off on that floor.
It will then open its doors as required and let people alight/board
Following which, when it closes its doors, it then determines which direction it needs to move in next.

If it no longer has any calls to respond to, it will simply move into its "idle sequence" where it will check if it is on its idle floor, if not, it will wait for a bit before it starts its movement to its designated idle floor.
When the elevator starts moving to its idle floor, it cannot be disturbed and will not respond to any calls.
Thus, when it reaches its idle floor, it will check again to see if it still needs to respond to any other calls.

## Elevator Movement Logic
Each elevator is programmed to follow the same operation logic.

It follows the SCAN algorithm.

This movement logic has been shown to be the most optimal for a single shaft elevator as it prevents starvation of service to less frequented floors.
This means that if the lift is going up, the elevator will keep servicing calls that are above it until it needs to start going down and vice versa.

The logic flow is as described below:

### Movement Logic Steps
Assume the Elevator is moving UP

1. Check if there are 
    - any calls going up that are above the lift's current floor
    - any calls going down that are above the lift's current floor
2. If there are any calls, then continue going UP
3. If there are no more calls going above, check if there are
    - any calls going down that are below the lift's current floor
    - any calls going up that are below the lift's current floor
4. If so, then change direction to go DOWN to respond to those floors
5. If no other calls to respond to, set the Elevator to a WAIT state
6. If the Elevator is on its idle floor, set the Elevator to an IDLE state


