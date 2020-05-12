# Creating Python virtual Environment:
### Why and when do you need it?
#### Virtual environment let you create an isolated workspace for a python application. This provides you flexibility of installing desired modules of specific versions needed for your data analysis. 
#### There are two options based on if a specific version of python (e.g 3.8.1) is required or choice is between python2 (can be python 2.7) and python3
A. A specific version of python is needed e.g. python/3.8.1
# To do that lets first create a directory where all your different python environment (if you choose to have more than one virtual environment) related files will be stored. The directory is created only once when you create your first virtual environment.
mkdir python_env
#move into the directory cd python_env
#Load the specific version of python module you want to use. Here python/3.8.1 module load python/3.8.1
# Now we create a virtual environment named “my_env” that we can configure based on our project needs. Any name can be chosen for the environment. Here it is “my_env”.
#This will create a directory in which all files related to “   ”. This include python version, packages etc.
# is optional. It will display my_env at command prompt to help you identify which environment is active.
# remove the python module
module rm python/3.8.1
# Let’s activate the virtual environment “my_env”.
# You have to activate virtual environment every time you want to use python for package installation or
python based data analysis.
source my_env/bin/activate
# AT THIS POINT YOU CAN DO THE FOLLOWING
# 1. Install packages (Numpy, Scipy, Pandas etc) you need using pip
pip install packageName
#e.g
pip install numpy
pip install rsa==3.4.2. # A specific version here 3.4.2 of rsa will be installed.
# 2. Invoke python and can run your scripts/commands in it.
python
# Once you are done with package installation/ data-analysis deactivate the environment
deactivate
      virtualenv my_env --prompt my_env
   --prompt my_env
my_env
      
B. Creatingenvironmentwithpython2orpython3
# To do that lets create a directory where all your different python environment (if you choose to have more than one virtual environment) related files will be stored. The directory is created only once when you create your first virtual environment.
mkdir python_env
#move into the directory cd python_env
# Now we create a virtual environment named “chipseq” that we can configure based on our project needs. Any name can be chosen for the environment. Here it is “ ”.
#This will create a directory in which all files related to “ ”. This include python version, packages etc.
(a) If python3 is required for environment.
virtualenv chipseq --python=python3 --prompt chipseq
(b) If python2 is required for environment.
# is optional. It will display at command prompt to help you identify which environment is active.
# Let’s activate the virtual environment “chipseq”.
# You have to activate virtual environment every time you want to use python for package installation or python-based data analysis.
source chipseq /bin/activate
# AT THIS POINT YOU CAN DO THE FOLLOWING
# 1. Install packages (Numpy, Scipy, Pandas etc) you need using pip
pip install packageName
# 2. Invoke python and can run your scripts/commands in it.
python
# Once you are done with package installation/ data-analysis deactivate the environment
deactivate
Advantage:
I. You can have different virtual environments with different python version running in them with different packages inside each of them.
II. It is easy to control conflicting packages.
NOTE:
(a) Trytobeinpython_envdirectorywheneveryoucreateanewvirtualenvironment. Sothatall you virtual environments are tidly stored at a single place.
(b) You can invoke or use an environment from anywhere in cluster. User does not has to be in python_envdirectory. Simplyexecutesource<environmentName>/bin/activate
     virtualenv chipseq --python=python2 --prompt chipseq
chipseq
 chipseq
   --prompt my_env
my_env
        
