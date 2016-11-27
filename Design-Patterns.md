# Template Method

Diagram            		   |  Implementation
:-------------------------:|:-------------------------:
![](https://sourcemaking.com/files/v2/content/patterns/Template_Method.svg)  |  ![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/4a6b9bfa7d98c500f98d93fe3b35c25518da9ea0/Imagens/Design%20Patterns/Template%20Method.PNG?raw=true)
        `Interface EasyScoreCalculator from which the method calculateScore will be implemented by the user.`
        
        `public interface EasyScoreCalculator<Solution_> {`

            `/**`
             `* This method is only called if the {@link Score} cannot be predicted.`
             `* The {@link Score} can be predicted for example after an undo {@link Move}.`
             `* @param solution never null`
             `* @param initScore {@code <= 0}, managed by OptaPlanner, needed as a parameter in the {@link Score}'s creation`
             `* method, see {@link Score#getInitScore()}`
             `* @return never null`
             `*/`
            `Score calculateScore(Solution_ solution, int initScore);`

        `}`

# Factory
Diagram            		   |  Implementation
:-------------------------:|:-------------------------:
![](https://sourcemaking.com/files/v2/content/patterns/Factory_Method.svg)  |  ![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/dae833d8b37c9a3fa303725b9ea6595d500dd406/Imagens/Design%20Patterns/Factory.PNG?raw=true)
        `Class ValueRangeFactory`

         `/**`
             `* Build a {@link CountableValueRange} of both {@code boolean} values.`
             `* @return never null`
             `*/`
            `public static CountableValueRange<Boolean> createBooleanValueRange() {`
                `return new BooleanValueRange();`
            `}`

            `/**`
             `* Build a {@link CountableValueRange} of all {@code int} values between 2 bounds.`
             `* @param from inclusive minimum`
             `* @param to exclusive maximum, {@code >= from}`
             `* @return never null`
             `*/`
            `public static CountableValueRange<Integer> createIntValueRange(int from, int to) {`
                `return new IntValueRange(from, to);`
            `}`


# Abstract Factory
Diagram            		   |  Implementation
:-------------------------:|:-------------------------:
![](https://sourcemaking.com/files/v2/content/patterns/Abstract_Factory.svg)  |  ![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/1f71014390a185c57fbceb0ac5045819d3f66126/Imagens/Design%20Patterns/AbstractFactory.PNG?raw=true)
        `public abstract class SolverFactory<Solution_> {`

            `// ************************************************************************`
            `// Static creation methods: XML`
            `// ************************************************************************`

            `/**`
             `* Uses {@link KieServices#getKieClasspathContainer()}.`
             `* @param solverConfigResource never null, a classpath resource in the {@link KieContainer}`
             `* as defined by {@link ClassLoader#getResource(String)}`
             `* @return never null`
             `*/`
            `public static <Solution_> SolverFactory<Solution_> createFromKieContainerXmlResource(`
                    `String solverConfigResource) {`
                `KieContainer kieContainer = KieServices.Factory.get().getKieClasspathContainer();`
                `return new XStreamXmlSolverFactory<Solution_>(new SolverConfigContext(kieContainer))`
                        `.configure(solverConfigResource);`
           `}`

# Iterator
Diagram            		   |  Implementation
:-------------------------:|:-------------------------:
![](http://www.dofactory.com/images/diagrams/net/iterator.gif)  |  ![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/4f3066ee2b4f149e65bf3d22757e4cdd06fdc3f0/Imagens/Design%20Patterns/Iterator.PNG?raw=true)
        `public abstract class ValueRangeIterator<S> implements Iterator<S> {`

            `@Override`
            `public void remove() {`
                `throw new UnsupportedOperationException("The optional operation remove() is not supported.");`
            `}`

        `}`
    
# Observer
Diagram            		   |  Implementation
:-------------------------:|:-------------------------:
![](https://sourcemaking.com/files/v2/content/patterns/Observer.svg)  |  ![](https://github.com/MESW-ADS-OptaPlanner/Resources/blob/22fe8d3836d3536ce589e69eaf9ab197c6a8495d/Imagens/Design%20Patterns/Observer.PNG?raw=true)
    `public static class SecondShadowUpdatingVariableListener extends VariableListenerAdapter<TestdataExtendedShadowedParentEntity> {`

        `@Override`
        `public void afterEntityAdded(ScoreDirector scoreDirector, TestdataExtendedShadowedParentEntity entity) {`
            `updateShadow(scoreDirector, entity);`
        `}`

# Other patterns

* Timeslot Pattern: Assign to a Fixed-Length Timeslot
* TimeGrain Pattern: Assign to a Starting TimeGrain
* Chained Through Time Pattern: Assign in a Chain that Determines Starting Time

ref:
https://docs.optaplanner.org/6.5.0.Final/optaplanner-docs/html_single/index.html#designPatterns