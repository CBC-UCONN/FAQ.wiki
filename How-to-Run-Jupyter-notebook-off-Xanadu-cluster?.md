#### How to run JupyterNotebook using resources on Xanadu cluster?

- NOTE1 :  Use `xanadu-submit-int` to connect to cluster.  The instructions won't work on `xanadu-submit-ext`.
- NOTE2 :  Have your UCHC VPN connected. This is `pulsesecure` VPN, not `Cisco`.


This tutorial will guide you as to how to run JupyterNotebook on xanadu cluster.  To do that first we have to run jupyter notebook on cluster either in an interactive session or as a batchjob.  Once the jupyternotebook is running we will use SSH tunneling to get the display on our local browser.

Step1: Create a conda environment that has all the python packages/modules installed that you would like to use.  In the same environment also install `jupyter`
```
conda install -c anaconda jupyter 
```
Now you have to run jupyter notebook either in in interactive session or as a batch script

#### Batch Script
Create the script (`Xanadu_jupyNBook.sh`) with the instructions below in your home directory.  You will need this only one script for multiple sessions.  

```
#!/bin/bash
#SBATCH -J jupyNBook
#SBATCH -p general
#SBATCH -q general
#SBATCH -t 1-00:00:00 # Run for 1 day
#SBATCH --mem=20G
#SBATCH -c 1
#SBATCH -o jupyternotebook.out

# get tunneling info
XDG_RUNTIME_DIR=""
node=$(hostname -s)
user=$(whoami)
cluster="xanadu-submit-int"
port=$(shuf -i 2222-22222 -n 1)
CondaEnvironment=${1}

# print tunneling instructions jupyter-log

echo -e "

###   Command to create ssh tunnel:

ssh -N -f -L ${port}:${node}:${port} ${user}@${cluster}.cam.uchc.edu

###    Use a Browser on your local machine to go to:

localhost:${port}  (prefix w/ https:// if using password)

"

# load modules or conda environments here
source ~/.bashrc.   # this is specific to my environment
conda activate ${CondaEnvironment}  # loading base environment

# Run Jupyter
jupyter-notebook --no-browser --port=${port} --ip=${node}
```

**NOTE**

- `#SBATCH -c 1` Donot increase the cpu requirement unless you will be running parallel process
- `#SBATCH --mem=20G` Increase or decrease this value as per need, please donot oversubscribe. 
- `#SBATCH -t 1-00:00:00` This will run the Jupyternote book for a day.  

Once the above variables are set `cd` to the directory where you have data and want to run notebook.  Then submit the script witha `sbatch` command.

```
cd /path/to/data/directory
sbatch ~/Xanadu_jupyNBook.sh CondaEnvironment
```
While submitting the script change the `CondaEnvironment` to appropritae environment name.

Now monitor the job with `squeue` and wait till the job starts running i.e, `STATUS` changes to `R`. After that open the `jupyternotebook.out` file created in the directory.  You will see the following message

```
Command to create ssh tunnel:

ssh -N -f -L 8889:xanadu-06:8889 vsingh@xanadu-submit-int.cam.uchc.edu



Use a Browser on your local machine to go to:

localhost:8889  (prefix w/ https:// if using password)


[W 12:14:48.913 NotebookApp] Loading JupyterLab as a classic notebook (v6) extension.
[W 2023-05-31 12:14:48.918 LabApp] 'port' has moved from NotebookApp to ServerApp. This config will be passed to ServerApp. Be sure to update your config before our next release.
[W 2023-05-31 12:14:48.918 LabApp] 'ip' has moved from NotebookApp to ServerApp. This config will be passed to ServerApp. Be sure to update your config before our next release.
. . . [MORE]

```

**NOTE: The port number are randomly generated and hence it may not be 8889 as shown here.  Thats fine but keep a note of it.**

copy the `ssh -N -f -L 8889:xanadu-06:8889 vsingh@xanadu-submit-int.cam.uchc.edu` line (2nd) from the file and open another terminal on your local machine [ **Donot connect to cluster** ]and paste the copied command and hit ENTER. Provide password if requested/asked.

copy `localhost:8889` from `jupyternotebook.out` [4th line from top of file]  Now open a browser on your local machine and paste this address and hist enter.  If successfull you would see jupyter notebook page with directory contents.

**CLOSING SESSION** 

- STEP1:  **Save** the python notebook. 
- STEP2: Close the notebook tab on the browser.
- STEP3: Close the ssh tunnel with the commands below (replace 8889 with your port number) 

    ``` lsof -i tcp:8889 ``` 
   
   this will list process IDs (PID).  Kill process 
   
   `kill -9 <PID>`



-STEP4: Logon to Xanadu cluster and cancel the job with `scancel`

-----
Please be considrate and donot spin multiple sessions.

-----
Source: https://researchcomputing.princeton.edu/support/knowledge-base/jupyter