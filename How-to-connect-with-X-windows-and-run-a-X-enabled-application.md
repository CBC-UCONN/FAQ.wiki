This tutorial shows how to connect the Xanadu cluster and run a X enabled application using Mac computer.

### Step 1.
From a Mac you need to use a program called Xquartz. It is not installed by default, but it's free   
[https://www.xquartz.org/](https://www.xquartz.org/)

Once that is installed, then you can launch it, and it will open an xterm. From that xterm, you can verify that the $DISPLAY variable is automatically set:
```
echo $DISPLAY
```

 ![](https://github.com/CBC-UCONN/FAQ/blob/master/img/xwindows_1.png)
 
### Step 2. 
Than you can invoke tunneling of the Xwindows to your local display using the -X or -Y option. I recommend using -Y:  
``` 
ssh -Y <USER_NAME>@xanadu-submit-ext.cam.uchc.edu
```
Once on a submit node, you may again verify your DISPLAY variable:  
```
echo $DISPLAY
```
This will be different than on your local system, but as long as it is not blank, then you will be able to open Xwindowed applications, e,g.
xterm. 


### Step 3. 
However, please do not run compute jobs on the submit nodes. The above simply verifies that you have successfully forwarded your Xwindows connection. To actually run an interactive job, you'll need to use the srun command with the --x11 flag:  
```
srun --x11 --partition=general --qos=general --mem=2G --pty bash
``` 

Of course, you should set your memory requirements to whatever you may actually need. Once you have a prompt returned, you can again verify that things worked as expected with echo $DISPLAY and/or xterm. Or you may simply run your X enabled application.   




