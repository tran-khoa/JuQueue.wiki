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
and should be located in `{def_dir}/experiments`.
As no runs are defined, this experiment currently does nothing.

## Defining Runs
A run defines the command to be run and the environment in which it runs it.
A minimal run is a Python [dataclass](https://docs.python.org/3/library/dataclasses.html) that can be defined as follows:
```python
run = RunDef(id="run1", experiment_name=self.name, cmd=["echo", "Hello world!"], cluster="example_local")
```
- `id` must be unique inside of an experiment. This allows the same run to be updated (e.g. to change some parameters). The `id` also determines the working directory of the run, which will be created automatically in `{work_dir}/{experiment_name}/{id}`.
- `experiment_name` must be set to the parent experiment name (this is an unfortunate limitation of the current interface).
- `cmd` is the executed command as a list of parameters. JuQueue takes care of e.g. quoting paths with spaces via `shlex`.
- `cluster` is the name of the cluster the run should be executed on, as defined in `{def_dir}/clusters.yaml`
All properties of the RunDef can be read/set using the dot-notation (as the RunDef is a dataclass)

### Parametrized Runs
Instead of defining parameters via `cmd`, you can define the `parameters` dictionary:
```python
run.parameters["key1"] = [42]
run.parameters["work-dir"] = self.path / "outputs"
```
Per default, the parameters are appended to the `cmd` in argparse format, e.g.
```bash
echo "Hello world!" --key1 "[42]" --work-dir /home/user/juq_work/unique_experiment_name/run1/outputs
```
An alternative format is available by setting `run.parameter_format='eq'`, which gives
```bash
echo "Hello world!" "key1=[42]" "work-dir=/home/user/juq_work/unique_experiment_name/run1/outputs"
```

#### Using previous definitions
A possible use-case for parametrized runs is post-processing or fine-tuning previous runs.
For example, we can create a new experiment

```python

from juqueue import ExperimentDef, RunDef, ExecutorDef

from .prev_experiment import Experiment as PrevExperiment

class Experiment(ExperimentDef):
    @property
    def name(self):
        return "unique_experiment_name"
    @property
    def runs(self):
        runs = []
        for prev_run in PrevExperiment().runs:
            runs.append(RunDef(id=f"{prev_run.id}.postprocess", 
                experiment_name=self.name, 
                cmd=["postprocess.sh", prev_run.parameters['work-dir'] / "checkpoint.pt", 
                cluster="example_local"))
        return runs
```

### Run Paths
Observe that you have access to the run-specific work directory via `self.path` and the run-specific log directory via `self.log_path`. 
These paths can be created like pathlib's [pathlib.Path](https://docs.python.org/3/library/pathlib.html) using the `/` operator, but should be considered abstract, i.e. the path is resolved only during run-time.

### Abstract Runs
Often, runs share a common set of parameters and differ only in a few. In that case, an abstract run should be created with all the common parameters.

```python
base_run = RunDef.create_abstract(
            experiment_name=self.name,
            cluster="cluster_name",
            cmd=["python3", "-c",
                 "import torch; import torchvision; print(torch.version.cuda);import os;"
                 "print(os.environ.get('CUDA_VISIBLE_DEVICES', 'not set'));",
                 "print(sys.argv)"],
            parameters={
                "param1": "value1"
            }
        )
```

You may not return an abstract run. Instead, use `base_run.fork(new_run_id)` to create a new run. For example
```python
runs = []
for lr in (0.01, 0.001, 0.0001):
    run = base_run.fork()
    run.parameters["lr"] = lr
    runs.append(run)
return runs
```

## Defining executors
Per default, any RunDef has a default executor definition `run.executor`. The executor can be modified via `run.executor.key` or by creating a new executor definition:

```python
exec = ExecutorDef(venv="~/.virtualenvs/env1", cuda=True)
run.executor = exec

# or
run.executor.env["DEBUG"] = 0
```

These options can be overridden:
- `env`: Dictionary, defining further environment variables
- `python_search_path`: List of paths appended to the `PYTHONPATH` environment variable
- `venv`: Path to a python virtual environment
- `prepend_script`: List of commands executed prior to the run command, e.g. `module load Python`
- `cuda`: If True, `CUDA_VISIBLE_DEVICES` will be set according to the slot [in a later version: slots] used on the node.