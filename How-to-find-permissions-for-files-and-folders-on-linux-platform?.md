When you are working on a Linux platform like on common HPC clusters the most common error encountered will be `Permission denied` as part of an error message.  The following document explains some basics concepts on permission, what they mean and how they can be set/changed.

### Different permissions:
From a user perspective, there are 3 most common permissions on Linux platform. Each permission can be represented by a single letter and have a numeric value associated with it. Lets look into them

#### Table 1
| Permission      | Numeric value | Explanation     |
| :---        |    :----:   |          ---: |
| x      |   1      |  Execution : Applicable to scripts this permission allows a user to execute (Run) the script  |
| w   | 2        | Write : This permission allow to modify contents of a file or Script                             |
| r   | 4        | Read  : This permission allow to read the contents of the file or script                         |

Typically when we setup permission for a file and folder we specify the status of r,w and x. The three permission are written as rwx (if all 3 are granted), a `-` indicates a particular permission is denied.  Lets explore some examples,

#### Table 2
| Permission      | Numeric value | Explanation     |
| :---        |    :----:   |          ---: |
| ---      |   0      |  No Read, No Write and No Execute permission  |
| --x | 1        |  No Read, No Write only Execute permission                            |
| -w-  | 2    |  Only Write, No Read and No Execute permission                         |
| -wx  | 3 (2+1)      |  No Read, but Write and Execute permission  |
| r--  | 4        |  Only Read, No Write and No Execute permission                            |
| r-x  | 5  (4+1)     |  Read and  Execute permission but no write permission                        |
| rw- | 6 (4+2)       |  Read and Write but No Execute permission                            |
| rwx  | 7  (4+2+1)     |  Read write and Execute permission are set                        |

### Permissions of file and folders
In order to find the permissions associated with files and folder in directory we have to list contents of the directory using `ls` command with `-l` flag to display the long or line format. an example is given below

```
>ls -l
drwxr-xr-x 2 vsingh singhlab       0 Jul  7 18:11 dir1
-rwxr-xr-x 1 vsingh singhlab       0 Jul  7 18:08 file1
-rwxrwxrwx 1 vsingh singhlab       0 Jul  7 18:08 file2
-rwx------ 1 vsingh singhlab       0 Jul  7 18:08 file3
-rwxr-x--- 1 vsingh singhlab       0 Jul  7 18:08 file4
```

| Permission | subfiles/ folders | User| Group | Size (in bytes)| Time Stamp | Name of file or Directory|
| :---        |    :----:   |          ---: | :---        |    :----:   |          ---: |          ---: |
|`drwxr-xr-x` |2 |vsingh |singhlab |      0 |Jul  7 18:11 |dir1 |
|`-rwxr-xr-x `|1 |vsingh |singhlab |      0 |Jul  7 18:08 |file1 |
|`-rwxrwxrwx `|1 |vsingh |singhlab |      0 |Jul  7 18:08 |file2 |
|`-rwx------ `|1 |vsingh |singhlab |      0 |Jul  7 18:08 |file3 |
|`-rwxr-x--- `|1 |vsingh |singhlab |      0 |Jul  7 18:08 |file4 |

Lets understand some key concepts here
`User` is the owner of the files and directories.
`User` belongs to a group. Group may have additional members. Think group as a team or lab members.
`others` Anyone else using the cluster which is not part of the group.

Above permissions`-rwxrwxrwx` have 10 characters (including `-`).
1. The first character represents if the listed item is directory `d` (dir1) or a file `-` (file1, file2 file3 and file).
2. The next 3 characters specify the permissions set for the User.
3. The next 3 characters specify the permissions set for the Group. Members of the group will have those permissions.
4. The final 3 characters specify the permissions set for `others`, i.e, everybody else using the cluster or system but is not part of the group.

| Permission | directory or file | User| Group | Others| Name of file or Directory|
| :---  | :---        |    :----:   |          ---: | :---        |    :----:   | 
|`drwxr-xr-x` |`d`|`rwx`|`r-x`|`r-x` |dir1 |
|`-rwxr-xr-x `|`-`|`rwx`|`r-x`|`r-x `|file1 |
|`-rwxrwxrwx `|`-`|`rwx`|`rwx`|`rwx `|file2 |
|`-rwx------ `|`-`|`rwx`|`---`|`--- `|file3 |
|`-rwxr-x--- `|`-`|`rwx`|`r-x`|`--- `|file4 |

### Changing permissions
Sometimes there is a need to change the permission of file and directories.  This can be done only by the owner of the file or directory using the `chmod` command.  The command is execute as 
```
chmod UGO fileName
chmod UGO DirName
chmod -R UGO DirName
```
`U`, `G`, and `O` represent the permissions of the User, Group, and others respectively in numeric form (See table2).
#### example
lets say we would like to change permissions of file3 to set the following permissions
> User : Read, Write and Execute : 7 (from table2)

> Group : Read and Execute : 5 (from table2)

> Others : Read only : 4 (from Table2)

we will execute the `chmod` command as
```
chmod 754 file3 
```
this will change the permissions as
```
-rwxr-xr-- 1 vsingh singhlab       0 Jul  7 18:08 file3
```
That is how you can change the permissions of files.
For changing permissions for a folder there are 2 ways
1.  Change permissions of the main folder to values set by `UGO`(No change of permission to its contents)
```
chmod UGO DirName
```

2. Change the permission of the main folder and all the contents including the subfolder and files inside it to values set by `UGO`.
```
chmod -R UGO DirName
```


