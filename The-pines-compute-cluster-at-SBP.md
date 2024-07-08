# The `pines` compute cluster at SBP

## What is pines?
`pines` is the name of the *high-performance compute cluster* (HPC) at SBP. Simply, a HPC is a network which provisions hardware resources (CPUs, GPUs, and RAM) to users on demand.

### Architecture 
`pines` (and most HPCs) are configured as a *head node*, which handles user input/output, and *compute nodes*, which do computation. `pines` is configured as 12 CPU nodes of 32 cores each, and 6 GPU nodes with 2 GPUs and 32 CPUS each.[^1] All nodes are configured to run the Ubuntu Linux operating system and the SLURM job scheduler.

## How to connect
You must be connected to the SBP VPN to use pines.
- Request an account on pines in the chavez lab group.
- Install your favorite VPN app. If you are using an SBP machine, chances are you already have GlobalConnect installed.
- Log into myusername@vpn.discovery.org using your VPN.
- In Terminal (Mac OS) or an equivalent command line prompt, enter `ssh pines`
- Log into pines.

If successful, your command line prompt will change to look something like:
```(base) ochapman@pines:~$```

## User interface
Navigate and interact with `pines` as you would any Linux-based operating system through the command prompt.

## Chavez lab filesystem
Logging into `pines` will place you in your `$HOME` directory, `/home/myusername`. As a member of the `chavez_lab` group, and you also have personal storage space at `/mnt/beegfs/shares/chavez_lab/myusername`.  By default, only you have permissions to read, write or execute these files.

There is a large corpus of data, analyses, and results at `/mnt/beegfs/shares/chavez_lab/expanse`. By convention, these are accessible (read, write and execute) by all members of the Chavez lab group. 

```
# Chavez lab file system structure on pines:
/
├── mnt
|   └── beegfs
|       └── shares
|           └── chavez_lab
|               ├── myusername
|               └── expanse
|                   ├── anno # various annotation files associated with reference genomes including hg38, hg19, T2T, etc.
|                   ├── bin # software
|                   ├── collaborator_materials # data, scripts and other materials from collaborators or public repositories.
|                   ├── data # data generated in Chavez lab.
|                   ├── delivered # data included in a publication and published to a public data repository such as GEO.
|                   ├── projects # project folders
|                   └── scripts # one-file scripts, often calling the software in ../bin.
└── home
    └── myusername
```
Change the access permissions of a file (or a directory and its contents) to allow members of your group to read, write and execute using:
```
chmod -R ug+rwx [file]
```

## Footnotes

[^1]: On pines, check the status of the compute nodes using the `sinfo` command:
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

