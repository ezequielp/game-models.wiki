> Note: to correctly render math you will need a [chrome extension](https://chrome.google.com/webstore/detail/github-with-mathjax/ioemnmodlmafdkllaclgeombjnmnbima)

The aim of this article is to brainstorm possible models for the formation of trade routes between markets. As with the rest of this project, the aim is not to provide scientifically correct models but to provide models that yield interesting qualitative behaviors.

# Introduction

We define a route between two markets A and B as a link $A\to B$ that is used to trade certain good ti from A to B. For the purpose of this article a market is just a place that is used to trade a number of goods $t_1\ldots t_n$.

In a game, for example, the route could be a physical path that is used by shepherds to take sheep from a village that has a pasture to a miners town on a nearby mountain. The existence of that route does not imply that the same route will be used to trade gold (e.g. the path could be a steep pass through the mountain that is not suitable to transport cargo). In that example, the markets would be the village and the town; sheep and gold would be tradeable goods and the route would be the path that is used to trade sheep. As explained, there is no route between the village and the town for the good "gold".

We need to define models for both trade route formations as well as models to establish the amount of good traded per arbitrary unit time.

## First Model - routes are established to maximize profit of zero intelligence agents

If a good has a production cost PC on town A an a transportation cost TC through a possible route $A\to B$, then the total cost (TC) of selling that good on town B after transporting it through such route, would be PC + TC. 

We can think that upon reaching town B, agents become Zero Intelligence (ZI) Constrained agents as defined in [(Gode, Sunder 1993)](http://www2.econ.iastate.edu/tesfatsi/Gode%20and%20Sunder-JPE.pdf) and engage into a random double auction with the constraint of _ask_ing above TC and below a general price. On the other side of the auction, we will encounter interested agents with their own internal value for the good, that will randomly _bid_ between 0 and their own redemption value (RV, the value they can get from subsequently selling the good). In this model, a trade will happen when a bid price is above an ask price. Within this model, the market efficiency (i.e. total profit divided by maximum possible profit) becomes comparable to that of human traders, according to [(Gode, Sudner 1003)]. Also, the equilibrium price is collectively found during the trading session. However, as these are ZI traders, the equilibrium price is forgotten on the next trading session.

We have, then, a model with the following parameters for a tradable good i and route $A\to B$:

+ $PC_{ij}$: Production cost of good i for trader j. This is how much does it cost to trader j to get the good.
+ $TC_i$: Transportation cost of good i on route $A\to B$, which we will assume to be the same for all traders using the route.
+ $RV_{ik}$: The redemption value of good i for buyer j. This is for how much will the buyer sell the good if he acquired it.

Here, j is value between 1 and the total number of traders on the route I. k is a value between 1 and the total number of buyers K. i (the index representing the traded good) is not really a parameter of the model if you are only considering a specific good, as each good price formation is assumed to be independent on the other.

We have, then $I + K + 1$ parameters on this model. But we don't know the value of any of those. We need to think about the production chain if we want to obtain values for $PC_{ij}$ (e.g. to find out the cost of rising a sheep we need to know how much the farmer had to spend in terms of food and personal expenses to raise the sheep). We also need to think about the production chain the good is an element of if we want to figure out $RV_{ik}$ (e.g. how much money will the butcher get from killing and selling each sheep on his shop). Furthermore, we need to calculate the trading cost TCi of the route (e.g. a cost depending on the time wasted traveling on that road, an average cost of goods lost on that road due to burglars and other possible problems that you could encounter on that road).

For this model we'll assume TCi to be:
$$TC_i(l, d) = C\cdot l + D\cdot d$$

That is, $TC_i$ is only a function of two parameters of the road: the length of the road l and the danger of the road d. C and D are constants for all the roads.

$PC_{ij}$ and $RV_{ik}$ are more difficult to obtain. For this model we will assume $PC_{ij} = C_i + P_j$, a cost with two parameters $C_i$ (minimum possible cost) and an internal cost private to the trader. Likewise $RV_{ik}= S_i + R_j$, a minimum selling price for the good plus an private redemption value for the seller. Depending on the choices of $P_j$ and $R_j$, there will be an Induced Supply and Demand functions for the market, as shown in [(Smith, 1976)](http://econ.ucsb.edu/~oprea/176/Induced.pdf), and from there it is deduced that there will be an equilibrium price.

### Simulation

The algorithm we will implement needs to consider every pair of k-nearest neighboring markets, which will be separated by a distance l and having a randomly determined risk of d. On each market and for each good there will be a number of sellers who own a good, and a number of buyers who demand the good. For this we can set each number to be a random number between 0 and 200.

Each trader will have a private cost or a private redemption value that will be added to the good minimum cost and minimum selling price. 

For each market A we consider its k neighbors and the market itself (as the route $A\to A$ is a 0 cost route), divide the sellers into k+1 random groups of equal size and assign those sellers to the neighboring markets. We proceed to do the same with all the sellers on all the markets.

Finally, you can run as many simulations as markets. Each simulation will run double auctions between the sellers from each neighbor market and a fraction of the sellers from other markets on the bid side, and the buyers on the target town on the ask side. We can repeat the auctions, each time with random bids and asks, removing markets and sellers that trade successfully. We can then use some heuristic to extract the rate of trade on road $A\to B$, taking into consideration that we want the sum of all $A\to X$ to be 1. One possibility is for each A, wait until one of the roads sold all its goods. At that moment, the remaining of the roads will have sold less than 100%, which means you can define the flow rate on each road to be:
$$\operatorname{f}(A\to B) = \frac{\operatorname{sold}(A\to B)}{\sum_{\substack{X=2}} \operatorname{sold} (A\to X)}$$

Those values can be used on a Markov Model to simulate the actual flow of goods.

### Discussion

Note that these double auctions are not meant to signify actual trades but are pre-simulation (costly simulations) that can be used to determine where will the good flow and in what proportions. This simulation are meant to simulate the market reaction to external factors, while the Markov Model is meant to simulate the normal day to day trade if we consider external factors to be constant.

Before doing the auctions, we can right away remove every seller whose internal costs is above the maximum redemption value on that town, as those sellers will never produce a transaction. Likewise, we can remove all buyers whose redemption value is below the minimum cost. From there, we can deduce which routes will be disabled without running any simulation. 

As the internal costs depend on the road length, we can see right away that this model does not need a k-nearest neighbor restriction as that restriction will come naturally as long as the length cost factor C is chosen appropriately. In particular, there won't be any active road of length L for good i such that $C\cdot L > \operatorname{max_j}(RV_ij)$

Likewise, if one were to plug in a model for the danger D, you could simulate the impact of outside factors like robbers, systematically bad weather, dragon invasion, etc in the price levels.

One other property of the underlying the model arises if we note that every good into consideration $G_i$ is part of at least one production chain $\{G_k\} \mapsto G_i \mapsto V_l$ that allows combined goods $G_k$ to be transformed into $G_i$ and $G_i$ (possibly in combination with other goods) to be transformed into something valuable $V_l$. The set of primary goods ${G_k}$ is what causes the cost of $G_i$, and $V_l$ is what gives a redemption value to $G_i$. $V_l$ can be a good on itself, or can be a valuable end product (nourishment, warmth, entertainment). The importance of this observation is that, if you define a "crafting tree" that indicates how every product can be transformed into other products and finally on valuables, then you can use the above simulation (plus the availability of basic goods) to figure out relative prices of the goods. The value of the final products would "propagate" upstream the crafting tree as demand while the basic goods availability would propagate downwards the crafting tree as supply. We need to establish, however, the feasibility of such simulation.

### Improvements






