Let's create a simple "Hello Word" example:

_Every 4 sec a text "Hello word example" will be logged to the console using log4j._

![hello_word](https://github.com/jan79ryba/low-code/assets/48435253/778eb162-7d6d-4f5a-892c-0fc946302bbd)

The workflow can be defined in the xml as follow:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<Configuration>
    <task class="lowcode.tasks.time.TimePeriodStart" id="1" >
        <parameters>
            <parameter id="1" value="4000"/>
        </parameters>
        <outputs>
            <output id="1" task="2" input="1" />
        </outputs>
    </task>
    <task class="lowcode.tasks.text.ConstantText" id="2">
        <parameters>
            <parameter id="1" value="Hello word example"/>
        </parameters>
        <outputs>
            <output id="1" task="3" input="1" />
        </outputs>
    </task><!--text -->
    <task class="lowcode.tasks.outputs.Logging" id="3"> <!-- logging -->
    </task>
</Configuration>
```