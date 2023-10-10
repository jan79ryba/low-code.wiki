The easiest way to create a custom task is to extend class Task Impl()


```java
public class MultiplierSignals extends TaskImp {

    @Input(id = 1, name = "input value")
    private double input = Double.NaN;

    @Output(id = 1, name = "output value")
    private double output = Double.NaN;

    @Parameter(id = 1, name = "multiplier")
    private double multiplier = 1;

    public MultiplierSignals(int taskId) {
        super(taskId);
    }

    /*
    * Executed only when isReady method returns True
    * Set input as NaN after execution.
    */
    @Override
    public void execute() {
        output = input * multiplier;
        input = Double.NaN;
    }

    /* Check if the input has been set */
    @Override
    public boolean isReady() {
        return !Double.isNaN(input);
    }
}
```