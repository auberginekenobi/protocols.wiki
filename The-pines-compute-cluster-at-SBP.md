# The `pines` compute cluster at SBP

## What is pines?
`pines` is the name of the *high-performance compute cluster* (HPC) at SBP. Simply, a HPC is a network which provisions hardware resources (CPUs, GPUs, and RAM) to users on demand.

### Architecture 
`pines` (and most HPCs) are configured as a *head node*, which handles user input/output, and *compute nodes*, which do computation. `pines` is configured as 12 CPU nodes of 32 cores each, and 6 GPU nodes with 2 GPUs and 32 CPUS each. All nodes are configured to run the Ubuntu Linux operating system and the SLURM job scheduler.
On pines, check the status of the compute nodes using the `sinfo` command:
```
(base) ochapman@pines:~$ sinfo
PARTITION  AVAIL  TIMELIMIT  NODES  STATE NODELIST
normal*       up   infinite      1  down* n005
normal*       up   infinite      9    mix n[001-002,006-012]
normal*       up   infinite      2   idle n[003-004]
low           up   infinite      1  down* n005
low           up   infinite      9    mix n[001-002,006-012]
low           up   infinite      2   idle n[003-004]
high          up   infinite      1  down* n005
high          up   infinite      9    mix n[001-002,006-012]
high          up   infinite      2   idle n[003-004]
gpu-normal    up   infinite      2    mix gpu[002-003]
gpu-normal    up   infinite      4   idle gpu[001,004-006]
```


## How to connect
You must be connected to the SBP VPN ([user]@vpn.discovery.org) to use pines.