There are different levels at which we want to log the loss values and perhaps other metrics.

```
   Model
     │
     ├──Sampler
     │     │
     │     └──Loss
     │
     │
     │
     ├──Inf_net
     │     │
           └──Loss
```
The main way of reporting the metrics is by calling the `get_metrics` method on the main model. When it is called, it will create a dictionary, fill it with the main metrics, and then it will call the corresponding method on `Sampler` and `Inf_net`. The `Sampler.get_metrics` and `Inf_net.get_metrics` will return their individual metrics in a possibly nested dictionary, which the `Model.get_metrics` will flatten and append to its output dict. This way of reporting metrics is mainly for the console log.

For more detailed reporting, we will use plots and callbacks.

# General logging framework

The `modules/logging.py` contains the classes required for logging. The main class is the `LoggingMixin` which should be used as one of the base classes for all modules/classes that require logging to be enable, for example, Model, Sampler and Loss. The `LoggingMixin` will expose the `log()` method that can be used to log any scalar or vector. In order to inform the `LoggingMixin` about what type of quantities we will be logging, we will need to add and entry in `self.logging_buffer` dictionary. The key of the entry can be any string and the value will be an instance of `LoggedValue` (any of its subclasses). 


