# Architectural Style

The architectural style that better describe this application is **Pipes and Filters**. The best way to justify our choice is to refute some of other options.

# Refuting other styles

### Data-Centered

In **Data-Center** or **Shared Memory** styles we can distinguish two types: **Repository** and **Blackboard**. In each one, the application stores the data and the data itself is the most important component in this architectural styles. In **_OptaPlanner_** there is saved memory but is deleted after each iteration.

### Call and Return

The **_OptaPlanner_** process data and returns the output, it can be considered call and return in a high level but internally the process has no main program but several stages and can pass the same stage several times. For the same reason, cannot be considered **Main Program/Subroutines**. The different layers of application can or not be connected to other layers but is not a well-formed structure like the **Layer** implies. (Tirei aqui a parte da base de dados. Pq existem N-tiers sem base de dados.) REVER TEM ERROS

### Independent Components

In this group, we can detect an **Event System** only because there is an UI interface that usually is an Event System but that is not the main purpose of the program.

### Virtual Machines

In this group, there are two styles **Rule-Based System** and **Interpreter**. This app it is not a **Rule-based system** because is not driven by rules. An **Interpreter** can be considered.

![Interpeter](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/master/Interpeter.png) 

There are some analogies between the interpreter and our application.
The input is the configuration set of the algorithm.
The output is the best score that the application achieved
The Data correspond to each score that is being fitted to the best solution.
The program being input is the XML or JSON files that are the data to the problem to be solved.
The internal state is the part of the application that detects if the best solution was achieved.
And the interpretation engine is the algorithm responsible to find the best solution where the inputs are the last solution.

Although there are some similarities between the components and the data-flow, the main purpose of the **interpreter** is to provide a processed data from an unprocessed data in runtime. Although internally, this application does that, is not the correct assume that the application is accessing and processing raw data and displaying processed. The application pick raw data and through several stages add information to data and produce an output.

## Data Flow

With no doubt that this is the group that our application fits better. There is an input and is processed, which produce an output. In this group there are two style to be considered, **Batch Sequential** and **Pipes and Filters**. It cannot be the first one because the software can be paused or stopped and output the best solution so far. Due to fitting process, the new score is obtained through the processed data of the last best score. There is an internal flow cycle that is controlled by the heuristics of the program. In conclusion, the style that better fits our application is **Pipes and Filters**. REVER TEM ERROS