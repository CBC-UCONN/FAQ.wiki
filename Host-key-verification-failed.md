**Q. I can not log into the Xanadu cluster, host key for xanadu-submit-ext.cam.uchc.edu has changed. How can I log in?**

**Answer**   
Using your own laptop/PC, open a terminal and please try the following commands.

1.  change directory to the home directory  
`cd ~/`   

2.  Then change directory to `.ssh` directory. Which is a hidden directory in the home directory.   
`cd .ssh`   

3.  Open the file labelled known_hosts using a editor, and remove keys(long string of number and character) for `xanadu-submit-int` and `xanadu-submit-ext`    

4.  Now login again xanadu-submit-ext or xanadu-submit-int and it will ask you to add to list of known hosts, say 'yes'   


