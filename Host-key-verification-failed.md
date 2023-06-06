**Q. I can not log into the Xanadu cluster, host key for xanadu-submit-ext.cam.uchc.edu has changed. How can I log in?**    
  
``` 
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@ WARNING: POSSIBLE DNS SPOOFING DETECTED! @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
The ECDSA host key for xanadu-submit-ext.cam.uchc.edu has changed,
and the key for the corresponding IP address 
is unknown. This could either mean that
DNS SPOOFING is happening or the IP address for the host
and its host key have changed at the same time.
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ECDSA key sent by the remote host is
.
Please contact your system administrator.
Add correct host key in /Users/USER_NAME/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /Users/USER_NAME/.ssh/known_hosts:8
ECDSA host key for xanadu-submit-ext.cam.uchc.edu has changed and you have requested strict checking.   
```    
    
  

**Answer**   
Using your own laptop/PC, open a terminal and please try the following commands.

1.  change directory to the home directory  
`cd ~/`   

2.  Then change directory to `.ssh` directory. Which is a hidden directory in the home directory.   
`cd .ssh`   

3.  Open the file labelled known_hosts using a editor, and remove keys(long string of number and character) for `xanadu-submit-int` and `xanadu-submit-ext`    

4.  Now login again xanadu-submit-ext or xanadu-submit-int and it will ask you to add to list of known hosts, say 'yes' .

5. Now that the cluster submit node is added to the list of your known hosts, It will let you connect without issues.


