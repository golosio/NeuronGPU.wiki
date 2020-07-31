## WORK IN PROGRESS

See the NEST tutorials:
https://nest-simulator.readthedocs.io/en/nest-2.20.1/tutorials/pynest_tutorial/part_1_neurons_and_simple_neural_networks.html

### Differences in usage between NeuronGPU and NEST
All aeif neuron models in NeuronGPU are multisynapse models.
The number of receptor ports must be specified at neuron creation:
```
# Create n_neurons neurons with n_receptor receptor ports
neuron = ngpu.Create("aeif_cond_beta", n_neurons, n_receptors)
```
If not specified, the number of neurons and the number of receptors are set to 1 and cannot be changed.
The receptor index starts from 0 (and not from 1 as in NEST multisynapse models).


