# Overall Results
For each Controller type and Idle Configuration type, we ran a simulation of 72000 units of time and collated the following statistics:
- Wait Time Per Passenger
- Proportion of Idle Time per Elevator

We then plot these results on a scatter plot as shown below:

For the Uniform Arrival Pattern
<br/><br/>
[[/images/overall_plot_uniform.png|uniform arrival]]

For the Ground Floor Heavy Arrival Pattern
<br/><br/>
[[/images/overall_plot_groundheavy.png|ground floor arrival]]

We see that among all the controllers, the Nearest Elevator policy works the best and is able to minimize both the idle time and wait times the best, regardless of the arrival pattern.

The top combinations and some of their statistics are shown in the tables below

Uniform Arrival Pattern:
|   | controller | idle floor config | num cycles | wait time |  idle time |
|--:|-----------:|------------------:|-----------:|----------:|-----------:|
| 1 |    Nearest |         (3, 3, 4) |        375 |  3.211126 |   0.117448 |
| 2 |    Nearest |         (3, 4, 4) |        391 |  3.217938 |   0.119769 |
| 3 |    Nearest |         (3, 3, 3) |        390 |  3.240747 |   0.116447 |
| 4 |    Nearest |         (4, 4, 4) |        398 |  3.258347 |   0.119106 |
| 5 |    Nearest |         (3, 4, 5) |        400 |  3.266873 |   0.120828 |

Ground Floor Heavy Arrival Pattern:
|   | controller | idle floor config | num cycles | wait time | idle time |
|--:|-----------:|------------------:|-----------:|----------:|----------:|
| 1 |    Nearest |         (3, 3, 3) |        310 |  3.211491 |  0.106031 |
| 2 |    Nearest |         (3, 3, 4) |        322 |  3.238365 |  0.109021 |
| 3 |    Nearest |         (2, 3, 3) |        316 |  3.251655 |  0.105699 |
| 4 |    Nearest |         (2, 3, 4) |        312 |  3.256100 |  0.108547 |
| 5 |    Nearest |         (3, 4, 4) |        294 |  3.257771 |  0.112682 |

# Focusing on Idle Configurations
We then focus on the various idle floor configurations for the Nearest Elevator policy and see which performs the best.

Uniform Arrival Pattern:
<br/><br/>
[[/images/compare_idle_config_uniform.png|uniform arrival idle config]]

Ground Floor Heavy Arrival Pattern:
<br/><br/>
[[/images/compare_idle_config_groundheavy.png|ground floor arrival idle config]]

Strangely, it seems that the configurations that have the lift between the 3rd and 4th floor are able to minimize the wait time the most.

For the Uniform Arrival pattern, this makes sense since the arrivals are evenly distributed over all the floors.
It is clear that idle floor configurations that are on the extreme ends such as `(1,1,1)` and `(6,6,6)` are heavily penalized.

However, for the Ground Floor Heavy pattern, this might be because the distribution of arrivals among the floors are not that significant. This potentially results in the elevators being in motion most of the time and hence not leading to a very significant improvement to have the elevators idle at lower floors. However compared to the Uniform Arrival pattern, we do see that for example, the idle floor configuration `(1,1,1)` does perform better than the `(6,6,6)` configuration. This does make sense since the arrivals and departures are primarily from the first floor.


# Fine-grained Results

## Wait Time by Floor
We also decided to look closer and compare the results betwen group controllers for the same idle configuration.

Uniform Arrival Pattern, with the idle configuration `(3,3,4)`:
<br/><br/>
[[/images/wait_time_comparison_graph_uniform.png|wait time uniform comparing controllers]]

Ground Floor Heavy Arrival Pattern, with the idle configuration `(3,3,3)`:
<br/><br/>
[[/images/wait_time_comparison_graph_groundheavy.png|wait time groundheavy comparing controllers]]

Upon closer inspection, we see that perhaps the Nearest Elevator policy may not be the best policy for all floors. It is able to significantly decrease the wait time for the floors closest to its idle floors, but for floors that are further away (e.g. Floor 6), the difference between the controller policies are not that significant. We can see that since the confidence intervals of the steady state averages overlap. This shows that the difference between the wait times is not significant enough.

## Proportion of Idle Time by Elevator

Comparing the Idle Time of each elevator

Uniform Arrival Pattern:
<br/><br/>
[[/images/elevator_comparison_graph_uniform.png|wait time uniform comparing controllers]]

Ground Floor Heavy Arrival Pattern:
<br/><br/>
[[/images/elevator_comparison_graph_groundheavy.png|wait time groundheavy comparing controllers]]


We see that for the Ground Floor Heavy Arrival pattern, the idle time for elevator 1 is significantly lower than the rest for the Zoning policy, this makes sense since its the only one that can service the first floor. The disparity between the elevator usage under the Zoning policy is very drastic compared to the distribution of usage in the case of the Random and Nearest Elevator policies.

Overall, we still see that the Nearest Elevator policy is the best at minimizing the idle time of the elevators.

