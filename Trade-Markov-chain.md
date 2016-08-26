=== Emission probability ===
The probability of emission of the edge leaving node <math>i</math> and arriving at node <math>j</math> is calculated using the 
softmax function:

![](http://mathurl.com/jnwsewn.png)
[[http://mathurl.com/jnwsewn]]
<math>\sigma(v)_{ij} = \frac{e^{v_{ij}}}{\sum_{k=1}^K e^{v_{ik}}}</math>

Where <math>k</math> runs over all the neighbors of node <math>i</math>.

The argument <math>v_{ij}</math> of the softmax function is calculated using attributes of the node and attributes of the edges. If we store the relevant node attributes in a column matrix <math>A_i</math> and the relevant edge attributes in a column matrix <math>w_j</math>, then:

<math>v_{ij} = A_i^T w_j</math>

=== Example ===

[[https://github.com/ezequielp/game-models/raw/master/prototypes/trade_graph.png|scale=1]]

A node represents a town. The town is characterized with the node attributes ''altruism'', ''greed'', ''guts''. Which represents its behavior against the edge attributes ''stock difference'', ''potential gain'' and ''danger''. Additionally, the edge has ''length'' which can be weighted by a node attribute ''mobility'' or simply by 1. 

[https://github.com/ezequielp/game-models/blob/master/prototypes/s_barabsi_economy.py This script] shows an example of this idea.

The values of the node attributes are arbitrary and are used to scale the different contributions of the edge attributes. The edges attributes could be calculated in the following way:

==== Stock difference ====
If <math>x_i</math> represents the stock of a good in city <math>i</math>, 

<math>\Delta x_{ij} = \frac{x_j - x_i}{\sum_{k=1}^K x_j}</math>

is the stock difference to neighboring cities. The sum in the denominator covers all the cities, so it is the total stock of the given good.

==== Potential gain ====
If <math>g(x)_i</math> represents the value of the good <math>x</math> in city <math>i</math>, 

<math>\Delta g_{ij} = \frac{g(x)_j - g(x)_i}{\sum_{k=1}^K g(x)_j}</math>

is the potential gain in trading with neighboring cities. The sum in the denominator covers all the cities, so it is the total perceived value of the given good.

==== Danger ====
Is calculated from events in the simulation. Could be the total number of deaths/robberies normalized by the total number of trades over the given edge.
