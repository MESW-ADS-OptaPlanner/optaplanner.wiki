Optaplanner is divided in 3 main components:
* API
* Config
* Impl

# Main Component Diagram

![Main CD](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Dev%20View/Main%20Component%20Diagram.png)

# API
* Backwards compatible API
* Mostly Interfaces

## Component Diagram

![API CD](https://raw.githubusercontent.com/MESW-ADS-OptaPlanner/Resources/2897e8eee8be68c5058d63d51b53a6bcc62eed77/Dev%20View/Component%20Diagram%20-%20API.png)

# Config
* Maps solver config XML.
* Builder of impl classes.
* User friendly, validation, configuration by exception.

## Component Diagram 

![Config CD](https://raw.githubusercontent.com/MESW-ADS-OptaPlanner/Resources/2897e8eee8be68c5058d63d51b53a6bcc62eed77/Dev%20View/Component%20Diagram%20-%20Config.png)

**NOTE: The number 2 in the end of the name of some components should be ignored.**

# Impl
* Runtime classes
* Includes optimization algorithms
* Performance friendly

# Important definitions
* Score - The score is an objective way to compare two solutions.
* Domain - Domain to be analyzed.
* Solver - Entity that solves the problem.
* Phase - One execution of the solver (Solver has several phases).
* Heuristic - Is any approach to problem solving, learning, or discovery that employs a practical method not guaranteed to be optimal or perfect, but sufficient for the immediate goals. (Wikipedia)
* Local Search - Local Search starts from an initial solution and evolves that single solution into a mostly better and better solution. It uses a single search path of solutions, not a search tree. At each solution
in this path it evaluates a number of moves on the solution and applies the most suitable move to
take the step to the next solution. It does that for a high number of iterations until it's terminated (usually because its time has run out).
* Exhaustic Search - Exhaustive Search will always find the global optimum and recognize it too. That being said, it doesn't scale (not even beyond toy data sets) and is therefore mostly useless.
* Partioned Search - For very big datasets, it is sometimes worthwhile to partition the datasets into smaller pieces.
* Construction Heuristic - A construction heuristic builds a pretty good initial solution in a finite length of time. Its solution isn't always feasible, but it finds it fast so metaheuristics can finish the job.

**SOURCE: OptaPlanner's official documentation Page: 313.**