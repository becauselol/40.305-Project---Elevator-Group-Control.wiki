Within the simulation, we are able to then modify various inputs to experiment with and find out how we can minimize our objectives with respect to various conditions

# Arrival Patterns
Elevator Control Systems need to be able to handle different kinds of arrival patterns.

Depending on the arrival pattern of customers, a group control system needs to adapt their parameters to achieve the same operational success.

While there are many types of arrival patterns, our project will focus on two as defined by our assumptions:
1. Uniform Arrival Pattern
2. Ground Floor Heavy Arrival Pattern

### Uniform Arrival Pattern
- Assumes that an equal amount of people arrive at every floor
- Equal proportion of people want to go from one floor to every other floor

SAMPLE INCLUDED HERE

### Ground Floor Heavy Pattern
- A fixed proportion of people arriving and leaving every floor
- An equal proportion of people go from ground floor to every other floor
- Same proportion of people going from ground to other floors is same as proportion going from other floors to ground
- Remaining proportion of people going between the remaining floors are split equally

SAMPLE INCLUDED HERE

# Group Control Strategy
For Group Control Strategy, we chose to adopt and test 3 strategies.
1. Random Assignment
    - This is our control strategy
2. Zoning Assignment
    - External calls from each floor are assigned to specific elevators
3. Nearest Elevator Assignment
    - External calls are assigned based on a heuristic based on the floor the elevators are on

Details on each assignment strategy and the respective code is shown below.

## Random Assignment

## Zoning Assignment

## Nearest Elevator Assignment

# Idle Floor Configuration

