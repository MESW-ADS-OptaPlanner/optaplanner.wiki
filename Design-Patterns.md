# Template Method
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
        `public abstract class ValueRangeIterator<S> implements Iterator<S> {`

            `@Override`
            `public void remove() {`
                `throw new UnsupportedOperationException("The optional operation remove() is not supported.");`
            `}`

        `}`
    
# Observer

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