## Setting up the definitions
1. Create a definitions directory, e.g. `mkdir -p $PROJECT/juq_def/experiments`.
2. Create the cluster definitions at `$PROJECT/juq_def/clusters.yaml`, e.g.
```yaml
jureca_cpu:
  type: slurm
  cores: 128
  memory: 500G
  max_jobs: 128
  num_slots: 128
  project: [PROJECT]  # set project here
  queue: dc-cpu
  scheduler_options:
    interface: ib0
  walltime: "24:00:00"
jureca_gpu:
  type: slurm
  cores: 128
  memory: 500G
  max_jobs: 4
  num_slots: 4
  project: [PROJECT]  # set project here
  queue: dc-gpu
  scheduler_options:
    interface: ib0
  walltime: "24:00:00"
  job_extra: ['--gres=gpu:4']
```

## Setting up JuQueue
- On `jurecaXX` login node
1. `pip install juqueue`
2. `mkdir $PROJECT/juq_work`
3. [TODO: Setup up definitions]
4. Obtain your UID: `echo $UID`
5. `juqueue --def-dir $PROJECT/juq_def --work-dir $PROJECT --port -1 --unix-socket /run/user/$UID/juqueue.sock`
   - `--port -1` disables access via the default port 51234 (which would allow other users to access the panel)
   - Instead, we use a unix socket.
- On your local machine
1. `ssh -N -L 51234:/run/user/[YOUR UID]/juqueue.sock [USERNAME]@jurecaXX.fz-juelich.de`
2. The controls can be reached via `localhost:51234` in a browser.

## Loading modules in your runs
You can load modules by modifying your executor, e.g.
```python
run = RunDef(...)
run.executor.prepend_script=[
    "module load Python/3.9.6",
    "module load PyTorch/1.11-CUDA-11.5",
]
```