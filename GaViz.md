# What is GaViz?

A long-standing problem with randomized, metaheuristics-based optimization algorithms like Genetic Algorithm (GA) is that while the results it obtains can be competitive compared to deterministic solutions such as linear programming and approximation algorithm, it eludes analysis, making it difficult to address the question of why at times it work optimally, and at other times far from optimality. There have been theoretical work to address this question, but in general, the setup assumed is that of toy problems.

GaViz is a visualization solution to the problem. While it is still work in progress (contributions welcomed), the vision is to enable dashboard-like analytics of GA output dump. The output dump here comprises of the population of individuals produced by GA at each generation. The idea is that by analyzing this data, one can gain insight into the inner working of a GA on a particular problem.

