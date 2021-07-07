On a cluster, there will be often a need of transferring large datasets from one location to another.  This page explains how that can be achieved.

Let's assume that there is a folder (with files or subfolders inside it) `novaseq_Trex_july2021` at location `/labs/CBC/CGI_data/` and we would like to copy the folder to another location `/archive/projects/EBP/Trex_project`.  We will use `rsync` to achieve syncing of the data between two different locations.  Let's compose a script `transfer.sh` using `nano` to achieve this
1. Step 1: Create and open `transfer.sh` file with `nano`
``` 
nano transfer.sh 
```
2. Step 2 : Add the code below to the script and change `SOURCE` and `DESTINATION` with paths of your source file/folder and destination folder respectively. Use cursor keys to move between the lines.

```
#!/bin/bash
#SBATCH --job-name=data_transfer
#SBATCH -p general
#SBATCH -q general
#SBATCH --mem=40G
#SBATCH --mail-user=your.email@uconn.edu
#SBATCH --mail-type=ALL
#SBATCH -o %x_%j.out

hostname

SOURCE=/labs/CBC/CGI_data/novaseq_Trex_july2021
DESTINATION=/archive/projects/EBP/Trex_project/novaseq_Trex_july2021

rsync -a $SOURCE $DESTINATION
```
Once the script is composed hit `CTRL + X` together to exit, answer `Y` to _Save modified buffer (ANSWERING "No" WILL DESTROY CHANGES) ?_ question and finally hit `ENTER` for _File Name to Write: transfer.sh_ .  
Your script is now ready.

Note that we donot have to create `novaseq_Trex_july2021` directory at the destination location `/archive/projects/EBP/Trex_project/`.  `rsync` will do it for us and will start the transfer of the data.

3. Step 3 : Submit the script for execution
```
sbatch transfer.sh
```
this will output a message with your jobid as shown below
```
Submitted batch job 3158236
``` 
`3158236` is the jobid number and it is different and unique for each submitted job. You will get a unique number for your submitted job.

4. Step 4: You will receive email notifications when your Job Starts and Ends.  You can also monitor the status of your job by using the command below
```
squeue -j 3158236
```
That will output information as shown below
```
            JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
           3158236   general transfer   USERID  R      14:50      1 xanadu-59
```
The value in column 5 shows the status of your job `3158236`.  Here it is `R` which indicates it is running.  The different values in column 5 can be
> `PD` : Pending, It may take some time to start so wait.
> `R`  : Running
> `CG` : Completion, Job finished just clearing up space.

#### NOTE 1: 
If `squeue -j 3158236` return nothing as shown below, that means the job has finished.
```
            JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
```

#### NOTE 2:
The submitted job will create a log file with filename `data_transfer-NNNNNN.out`.  `NNNNNN` is replaced with jobid number. Open this file using the command `less` as (replace NNNNN with your jobid number) and look for any errors in the file.
```
less data_transfer-NNNNNN.out
```
To close the visualization hit `q`.  
If there are no errors in the file then the transfer is successful.

#### NOTE 3:
If `Permission denied` is part of the error message.  This indicates that you do not have the required permissions to either the `SOURCE` or `DESTINATION` directory. Contact the owners of the directory to sort the issue. Not sure, how to find and interpret permissions, read this [document](https://github.com/CBC-UCONN/FAQ/wiki/How-to-find-permissions-for-files-and-folders-on-linux-platform%3F) on the topic.
