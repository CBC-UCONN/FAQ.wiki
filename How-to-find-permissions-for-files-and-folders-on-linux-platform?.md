When you are working on a Linux platform like on common HPC clusters the most common error encountered will be `Permission denied` as part of an error message.  The following document explains some basics concepts on permission, what they mean and how they can be set/changed.

### Different permissions:
From a user perspective, there are 3 most common permissions on Linux platform. Each permission can be represented by a single letter and have a numeric value associated with it. Lets look into them

#### Table 1
| Permission      | Numeric value | Explanation     |
| :---        |    :----:   |          ---: |
| x      |   1      |  Execution : Applicable to scripts this permission allows a user to execute (Run) the script  |
| w   | 2        | Write : This permission allow to modify contents of a file or Script                             |
| r   | 4        | Read  : This permission allow to read the contents of the file or script                         |

Typically when we setup permission for a file and folder we specify the status of r,w and x. The three permission are written as rwx (if all 3 are granted), a `-` indicates denied a particular permission lets explore some examples,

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

