# Overall Results
For each Controller type and Idle Configuration type, we ran a simulation of 72000 units of time and collated the following statistics:
- Wait Time Per Passenger
- Proportion of Idle Time per Elevator

We then plot these results on a scatter plot as shown below:

For the Uniform Arrival Pattern
<br/><br/>
[[/images/comparing_controllers.jpg|uniform arrival]]

For the Ground Floor Heavy Arrival Pattern
<br/><br/>
[[/images/comparing_controllers.jpg|ground floor arrival]]

We see that among all the controllers, the Nearest Elevator policy works the best and is able to minimize both the idle time and wait times the best, regardless of the arrival pattern.

The top combinations are shown in the tables below

Uniform Arrival Pattern:


Ground Floor Heavy Arrival Pattern:


# Focusing on Idle Configurations
We then focus on the various idle floor configurations for the Nearest Elevator policy and see which performs the best.

Uniform Arrival Pattern:
<br/><br/>
[[/images/all_idle_configs_nearest.jpg|uniform arrival idle config]]

Ground Floor Heavy Arrival Pattern:
<br/><br/>
[[/images/all_idle_configs_nearest.jpg|ground floor arrival idle config]]

Strangely, it seems that the configurations that have the lift between the 3rd and 4th floor are able to minimize the wait time the most.

For the Uniform Arrival pattern, this makes sense since the arrivals are evenly distributed over all the floors.
It is clear that idle floor configurations that are on the extreme ends such as `(1,1,1)` and `(6,6,6)` are heavily penalized.

However, for the Ground Floor Heavy pattern, this might be because the distribution of arrivals among the floors are not that significant. This potentially results in the elevators being in motion most of the time and hence not leading to a very significant improvement to have the elevators idle at lower floors. However compared to the Uniform Arrival pattern, we do see that for example, the idle floor configuration `(1,1,1)` does perform better than the `(6, 6, 6)` configuration. This does make sense since the arrivals and departures are primarily from the first floor.


# Fine-grained Results
We also decided to look closer and compare the results betwen group controllers for the same idle configuration.

Uniform Arrival Pattern:
<br/><br/>
[[/images/comparison_graph.png|comparing controllers]]

Ground Floor Heavy Arrival Pattern:
<br/><br/>
[[/images/comparison_graph.png|comparing controllers]]

Upon closer inspection, we see that perhaps the Nearest Elevator policy may not be the best policy for all floors. It is able to significantly decrease the wait time for the floors closest to its idle floors, but for floors that are further away (e.g. Floor 6), the difference between the controller policies are not that significant. We can see that since the confidence intervals of the steady state averages overlap. This shows that the difference between the wait times is not significant enough.

