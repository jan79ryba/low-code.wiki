The easiest way to create a custom task is to extend class TaskImpl.

We have to overwrite two methods:

```java
public boolean isReady()
public void execute()
```

Method **_isReady()_** is used to check if the task is ready to be executed. 

Method **_execute()_** is the main method of the task. In that method, the whole "magic" is happening. IMPORTANT! In this method we need to reset all parameters that are used in method **_isReady()_** otherwise **_execute()_** method will be called continuously


Let's create a simple task that multiplies the signal by the value given as a parameter. 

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