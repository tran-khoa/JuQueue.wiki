# Defining Experiments

A minimal experiment is defined as
```python

from juqueue import ExperimentDef, RunDef, ExecutorDef

class Experiment(ExperimentDef):
    @property
    def name(self):
        return "unique_experiment_name"
    @property
    def runs(self):
        return []
```
As no runs are defined, this experiment currently does nothing.