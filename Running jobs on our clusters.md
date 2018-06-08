The chromebooks are super cool, and great for going through our Getting Started guides in this wiki.
However, after you've run a few larger MD simulations (~1000 particles or more), you'll begin to notice that they aren't the fastest!
You need more power, and here in the CMELab, we have access to power in absolute spadefulls.
The following guide will help you get set up on our main supercomputers, and allow you to hit insane TPSes that will make you feel like nothing short of a molecular dynamics deity.


If you are unsure what 'TPS' stands for and why we want so many of them, you should have a look at the HOOMD tutorials in [[MD Tutorials]] first before looking at this guide.


Also, you'll need accounts on our supercomputing clusters - take a look at [[Accounts for computer clusters]] to get set up on Fry and Kestrel.


# What is a job scheduler and which one am I using? #


When we run simulations on clusters, we generally spend most of our time interacting with the job scheduler.
This is a very clever program that:
* Allocates the resources that we ask for for each job
* Creates a 'queue' that allows everyone to run jobs in a way that limits the average time we have to wait for a job to run, and is as fair as possible to all users
* Controls the execution, cancelling, and completion of our jobs
* Allows us to get important information from the cluster, such as what nodes are available, and how busy the queue is.

When we log onto our cluster we are dropped into a terminal session on the 'head node'.
You shouldn't run jobs on the 'head node' as this can make it respond slowly when other people are trying to get on and will frequently make the system administrators grumpy.
Instead, we ask the job scheduler to run our code on the 'compute nodes', where our code can run without disrupting anyone else's work.
The job scheduler is ordinarily the only thing to interact with the compute nodes on the cluster.


There are many types of job schedulers available, and it is completely up to the system administrator as to which one is installed on the cluster that you are using.
For our purposes, at the time of writing, the scheduler on Kestrel and Fry is called 'SLURM', and the secheduler on R2 is called 'PBS'.
Functionally, these both do the same thing, although the syntaxes are subtly different for both.


# SLURM #


## Quick Look ##
* To get the node topology, type `sinfo`
* To get the queue information, type `squeue`
* An example SLURM submission script is shown below, or is available as a file to copy for your project on `fry:/home/erjank_project/submit_template.sh` 

## Submission Script Anatomy ##


Here is a sample submission script for SLURM jobs. The file is saved as a bash shell script `submit.sh`.

```
#!bash

#!/bin/bash -l
#SBATCH -p batch
#SBATCH -J <JOB_NAME>
#SBATCH -o <LOG_OUTPUT_NAME>.log
#SBATCH -N 1
#SBATCH -n 1
#SBATCH --mail-user=<YOUR_EMAIL_ADDRESS>
#SBATCH --mail-type=All
#SBATCH -t 48:00:00
#SBATCH --gres=gpu:1

<SET UP ENVIRONMENT>
python <MY_SCRIPT.py>
```

We now go through the script line-by-line.
Note that each line that begins with `#SBATCH` is a direct command to SLURM.
Also, anything that has the angle brackets (<>) are placeholders that you should change to suit your project's needs.
The rest of the script will be specific to how you invoke your project, but generally it ends up looking pretty similar to what you would have to type to run your job locally.


* `#!/bin/bash -l` - This line (sometimes known as the shebang) tells the operating system to execute this file as a bash script, instead of something else.
* `#SBATCH -p batch` - The `-p` here stands for 'partition', which tells SLURM which nodes you want to run on.
The partition is just the name allocated by the system administrator to a specific group of nodes.
On clusters with different hardware configurations, it's sometimes useful to have several partitions.
In the case of Fry and Kestrel, however, we usually use the `batch` queue (not to be confused with `SBATCH`, which just means we're talking directly to SLURM and nobody else.)
* `#SBATCH -J <JOB_NAME>` - The `-J` here stands for 'job name'. This can be anything you like, but it's a good idea to use sensible job names so that you can quickly see which jobs are running and which ones aren't when you next type in squeue.
* `#SBATCH -o <LOG_OUTPUT_NAME>.log` - This is a very important line that tells the compute node where to output (that's what the `-o` is) the standard out (STDOUT) to.
You are probably used to having STDOUT directed to your terminal window, which is why you see a bunch of text appear when you run HOOMD jobs locally (telling you important things like how fast your simulation is running and how much longer it has to go).
Since we don't interact with the compute node directly, we would never see this output, unless we ask SLURM to redirect it to this file.
This command tells SLURM where we want that file to be.
Note that by default, if the file already exists, it will be deleted when your job first starts running, so usually it's a good idea to provide a unique output name for each job you are running.
* `#SBATCH -N 1` - The upper-case `-N` stands for the number of nodes to use for your job.
Keep this as 1, unless you really know what you're doing and have a good reason for running your code on multiple nodes.
* `#SBATCH -n 1` - The lower-case `-n` stands for the number of processing cores to use for your job.
This number depends a lot on the cluster's topology.
Fry and Kestrel have two CPUs on each node, each of which has 8 cores.
If you're running molecular dynamics simulations, the heavy computation is performed by the GPU, so you only need one CPU core to control it (any more would be a waste of resources).
Depending on how the code you are running is parallelized, it might make sense to change this number to be higher.
As before, unless you have a good reason, probably don't change it.
* `#SBATCH --mail-user=<YOUR_EMAIL_ADDRESS>` - You can put your e-mail address here if you like, and then SLURM will e-mail you when your job status changes (for instance when it is queued, when it starts to run, and if it gets cancelled, fails, or succeeds).
If you don't want any e-mail notifications, you can safely delete this line.
* `#SBATCH --mail-type=All` - You can change this to modify what notification e-mails you get from SLURM.
If you don't want any e-mails, delete this line too.
* `#SBATCH -t 48:00:00` - The `-t` stands for time limit, and you can use this to set a maximum time for your job, using the syntax `D-HH:MM:SS`.
The maximum value this can take is displayed for each partition when you do `sinfo`.
When your job has been running for this time, it will terminate (and not cleanly!).
That means if you set a time limit of 48 hours for your job that takes 49 hours and only creates an output at the end of the job (why did you do that to yourself??), you'll never see that output and the entire runtime will be wasted.
Always have a rolling output like a HOOMD energy log file, or a gsd trajectory to avoid disappointment if your job dies, the cluster goes down, or you set the wrong time limit!
On Kestrel, the maximum `-t` value is infinite, but it's still worth putting in an estimate of how long your job will take, because SLURM uses this value to work out the priorities (a short job takes precedence over a long job, so it will try to slot in a couple of short jobs first before it starts blocking out resources for the long job).



Your job can now be submitted to SLURM and run on the cluster by typing `sbatch submit.sh` from the containing directory.

# PBS #

Coming soon!

