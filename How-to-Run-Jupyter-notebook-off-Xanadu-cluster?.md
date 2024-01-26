## Introduction

This tutorial will show you how to run Jupyter Notebook on the Xanadu cluster. There are three steps:

1. Start the Jupyter Notebook server as a batch job. 
2. Establish an SSH tunnel from your local machine to the cluster node hosting your Jupyter Notebook server. 
3. Connect to the server using a web browser. 

**NOTE 1 :**  You must be connected via UCHC VPN. This is `pulsesecure` VPN, not `Cisco`.
**NOTE 2 :**  You must use the "internal" submit node `xanadu-submit-int` to connect to the cluster.  The instructions won't work using the "external" submit node `xanadu-submit-ext`.

## Step 1

First, install Jupyter in your home directory on the cluster. We recommend you use conda (which you may need to install if you have not already). 

This conda environment will need to contain all the python modules you want to use in your notebook. If you already have a python environment you're using, you can install Jupyter in that environment and use that. You can also use many other languages, including R, in a Jupyter Notebook. If you can't extrapolate from these directions how, please reach out for assistance. 

To create a new environment and install Jupyter:

```bash
# create a new environment named "jupyter"
conda create -n jupyter
# activate the environment
conda activate jupyter
# install jupyter in the environment
conda install -c anaconda jupyter 
```

With Jupyter installed, we can start a batch job that will run the Jupyter Notebook server on a compute node. 

#### Batch Script
Create the following script and name it `xanaduJupyterNotebook.sh`. This script can be re-used, you won't need a new copy for each new Jupyter Notebook session. 

```bash
#!/bin/bash
#SBATCH -J jupyNBook
#SBATCH --partition general
#SBATCH --qos general
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 1 # processors
#SBATCH --mem=20G # memory
#SBATCH -t 0-12:00:00 # Run time. here for 12 hours
#SBATCH -o %x_%j.out
#SBATCH -e %x_%j.err

# get info required to establish tunnel
XDG_RUNTIME_DIR=""
node=$(hostname -s)
user=$(whoami)
cluster="xanadu-submit-int"
port=$(shuf -i 2222-22222 -n 1)
CondaEnvironment=${1}

# print tunneling instructions to jupyter_tunnel_info.txt

echo -e "

###   Command to create ssh tunnel:

ssh -N -f -L ${port}:${node}:${port} ${user}@${cluster}.cam.uchc.edu

###    Use a Browser on your local machine to go to:

localhost:${port}  (prefix w/ https:// if using password)

" >jupyter_tunnel_info.txt

# load modules or conda environments here
source ~/.bashrc.   # when using a local conda install, this is required to add conda to your path
conda activate ${CondaEnvironment}  # loading conda environment containing jupyter and relevant software

# Run Jupyter
jupyter-notebook --no-browser --port=${port} --ip=${node}
```

#### NOTES ON RESOURCE USAGE

- **TIME LIMITS** `#SBATCH -t 0-12:00:00` This will run the Jupyternote book for a day. Please do not start Jupyter servers and leave them idle. Not setting a time limit will cause the server to run for the full 3 week job limit on the cluster. Running a server constantly that you pop in and use periodically over several weeks is *NOT* an appropriate use of this shared resource.  
- Select appropriate CPU and memory as with any other batch job. Unless you are doing parallel computations in your notebook, 1-2 CPUs should be plenty. If you don't know how much memory your notebook will need, start with 10-20G and increase it in future sessions if it's not enough for your application. 


Once the above variables are set `cd` to the directory where you have data and want to run notebook.  Then submit the script witha `sbatch` command.

```
cd /path/to/data/directory
sbatch ~/Xanadu_jupyNBook.sh CondaEnvironment
```
While submitting the script change the `CondaEnvironment` to appropriate environment name.

Now monitor the job with `squeue` and wait till the job starts running i.e, `STATUS` changes to `R`. After that, open the `jupyternotebook.out` file created in the directory.  You will see the following message.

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

**NOTE: The port numbers are randomly generated, so it may not be 8889 as shown here.  That's fine make a note of it.**

Copy the `ssh -N -f -L 8889:xanadu-06:8889 vsingh@xanadu-submit-int.cam.uchc.edu` line (2nd) from the file and open another terminal on your local machine [ **Do not connect to cluster** ]and paste the copied command and hit ENTER. Provide password if requested/asked.

Copy `localhost:8889` from `jupyternotebook.out` [4th line from the top of file]. Now open a browser on your local machine, paste this address, and hit enter.  If successful, you will see jupyter notebook page with directory contents.

**CLOSING SESSION** 

- STEP1:  **Save** the python notebook. 
- STEP2: Close the notebook tab on the browser.
- STEP3: Close the ssh tunnel with the commands below (replace 8889 with your port number) 

    ``` lsof -i tcp:8889 ``` 
   
   this will list process IDs (PID).  Kill process 
   
   `kill -9 <PID>`



-STEP4: Logon to Xanadu cluster and cancel the job with `scancel`

-----
Please be considerate and do not spin multiple sessions.

-----
Source: https://researchcomputing.princeton.edu/support/knowledge-base/jupyter