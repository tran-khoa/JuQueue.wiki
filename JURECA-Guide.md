## Setting up the definitions
WIP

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
1. `ssh -N -L 51234:/run/user/[YOUR UID]/juqueue.sock jurecaXX`
2. The controls can be reached via `localhost:51234