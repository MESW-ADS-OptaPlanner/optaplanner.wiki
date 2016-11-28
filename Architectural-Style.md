# Architectural Style

The architectural style that better describe this application is **Object Oriented**. The best way to justify our choice is to refute some of other options.

# Refuting other styles

## Data-Centered

In **Data-Centered** styles we can distinguish two types: **Repository** and **Blackboard**. In each one, the application stores the data and the data itself is the most important component. In **OptaPlanner** the only memory that is saved, it is saved in run-time and then is deleted, which means that this type of architecture style is not fitted to **OptaPlanner**.

## Independent Components

In this group there are two types of styles: **Communication Processes** and **Event Systems**.
Starting with **Communication Processes**, this style implies that there are several messages and each process communicates with each other using messages. To **OptaPlanner** there is a problem to be solved, with that the concept of message and process there are not taking into account.
**Event Systems** doesn't make sense because **OptaPlanner** does not use events. The only aspect that resemble to this type of style is that **OptaPlanner** can be used with a user interface, but as said before the main purpose of it is to solve a problem, so this style is not fitted to **OptaPlanner**.

## Virtual Machines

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

**Rule-Based System**
> "A classic example of a rule-based system is the domain-specific expert system that uses rules to make deductions or choices. For example, an expert system might help a doctor choose the correct diagnosis based on a cluster of symptoms, or select tactical moves to play a game." - Wikipedia

With that definition is possible to understand that **OptaPlanner** is not based in rules. It is not, also, a expertise in one area, because it solves problems of several areas.
 
## Data Flow

So, there is an input and is processed, which produce an output. In this group there are two styles to be considered, **Batch Sequential** and **Pipes and Filters**. It cannot be the first one because the software can be paused or stopped and still produces an output.

The other style is **Pipes and Filters**. What is it?
> "It consists of any number of components (filters) that transform or filter data, before passing it on via connectors (pipes) to other components. The filters are all working at the same time. The architecture is often used as a simple sequence, but it may also be used for very complex structures." - http://www.dossier-andreas.net/software_architecture/pipe_and_filter.html

**Pipes and Filters**, as well as **Batch Sequential**, uses the data and has several tasks to transform it to a desired output. However, the main difference between them, is that **Pipes** can have data that is reversed between each filter and re-used into another filter, while **Batch** demands to executed all transformations until the end. So, we think that **Opta** can not be inserted into these types of styles due to its complexity and scalability. Why? Because **Opta** was designed to be inserted in other applications (working as plug-in) something that can not be easily achieved using **Pipes and Filters**.

## Call and Return

The **OptaPlanner** process data and returns the output. With that it can not be considered **Call and Return**. Why?
* It can not be understood as hierarchy (**Main-program-and-subroutine**).
* It can not be understood as **Layer** because its business layer is inserted via XML or (direct) using API. Of course, it can be understood as 2-layer app

Concluding, the style that fits is **Object Oriented**. Why? As said before, this application can be used as plug-in and the best way to implement such a type of application is using an object-oriented structure, where easily can import a business logic and work with that. 
**Opta** is implemented in **JAVA**, **JAVA** is an **object-oriented** language, which allows the developer to implement scalable applications.
**Opta** uses diferente type of heuristics to find a result, where each heuristic can be understood as "object" that will try to get a decent result to the business logic inserted by the user (via API or XML). With that, several heuristics can run at the same time and each heuristic can exchange data between each others.

Supporting this choice is a quote collected from **OptaPlanner's** official documentation: https://www.optaplanner.org/learn/documentation.html
> With **OptaPlanner**, score constraints are written in an Object Oriented language, such as Java code or Drools rules. Such code is easy, flexible and scalable.