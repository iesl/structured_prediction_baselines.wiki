### Installing adapter package 
`pip install adapter-transformers` 

I strongly advise that you create another environment for this!  --> FYI, what I did for this was simply copying current virtual env directory (e.g. A ) to new name you want (e.g. B ) and then modifying `B/bin/activate` file.

### How adapter loading works. 

Loading a new adapter is as follows:
*  `import transformer`
*  load pretrained BERT (or RoBERTa): 
```
                transformer.add_adapter(
                    adapter_task_name,
                    config=adapter_config_name
                )
```
where `adapter_task_name` is simply a string that you assign (e.g. 'scorenn', 'tasknn') and `adapter_config_name` is one of the following strings: "pfeiffer", "houlsby", "pfeiffer+inv", "houlsby+inv". For our research, these different types are not so important and we can simply use "pfeiffer". 

For our usage, we want two adapters for 'tasknn' and 'scorenn' and thus we will use 'scorenn' & 'tasknn' throughout this documentation.

### Making adapters participate.

* In making adapters participate in the forward/backward loop, we have to activate its participation. 
This is how it's usually done: `transformer.set_active_adapters(adapter_task_name)`

The usual usage is using one adapter at a time, but for our usage, we want both 'scorenn' adapter and 'tasknn' adapter to participate. Thus, we can use  [Parallel](https://docs.adapterhub.ml/adapter_composition.html?highlight=parallel#parallel) module in adapterhub as following:

`model.active_adapters = ac.Parallel(adapter1, adapter2)`


### Choosing which adapter to backpropagate

`model.train_adapter(adapter_task_name)` only makes adapter parameters related to the `adapter_task_name` backpropagatable.

As we want to backpropagate to each adapter (scorenn, tasknn) in alternating fashion, we can simply do the following in the place where we used to activate `scorenn`, `tasknn` parameters exclusively.
```
# only finetune scorenn, freezing tasknn
model.train_adapter(scorenn)
...
# only finetune tasknn, freezing scorenn
model.train_adapter(tasknn)
```






