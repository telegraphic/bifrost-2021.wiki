## Your first blocks

If you're lucky, all the bits and pieces you need to build your pipeline are already blocks in bifrost. More likely, you have a particular algorithm you'd like to plug in. For this, you'll need to create a new block. This basically comes down to definining a class with two mandatory functions: `on_sequence()`, which is called whenever a new sequence is started, and `on_data()`, which is called whenever there is new data ready at the ring buffer.

### TransformBlock

A `TransformBlock` reads data from one ring buffer, does something to it, and then writes it out. Take this example, which adds a runtime-specified value to every element in the ring buffer:

```python
class UselessAddBlock(bfp.TransformBlock):
    def __init__(self, iring, n_to_add, *args, **kwargs):
        super(UselessAddBlock, self).__init__(iring, *args, **kwargs)
        self.n_to_add = n_to_add
        
    def on_sequence(self, iseq):
        ohdr = deepcopy(iseq.header)
        ohdr["name"] += "_with_added_value"
        return ohdr
        
    def on_data(self, ispan, ospan):
        in_nframe  = ispan.nframe
        out_nframe = in_nframe
        
        idata = ispan.data + self.n_to_add
        odata = ospan.data
        
        odata[...] = idata
        return out_nframe
```

This is a new class that subclasses `TransformBlock`. First, let's look at the `__init__` method. This takes two parameters:

* `iring` - an input ring buffer. This argument is required, but bifrost handles the setup of the ring buffers.
* `n_to_add` - this is a new argument that we've added ourselves.

The `super(UselessAddBlock, self)` call passes the `iring`, and optional `*args` and `**kwargs` on to the parent class for initialization. 

Next, we have an `on_sequence()` method that is called whenever a new sequence arrives. For example, reading a new file may trigger a new sequence, with new metadata in the header. The `on_sequence()` method requires an `iseq` argument, and needs to output its own sequence header. The `deepcopy` is (currently) required to make sure the original dictionary isn't passed on by accident. Note that all we are doing here is changing the name by appending a string.

Finally, there's the `on_data()` method that requires an `ispan` and `ospan` argument, for reading and writing data in and out of the ring buffers. `on_data()` needs to return the number of frames in the output span.