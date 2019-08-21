### First setup in your computer 
1. install git in your system 
1. make a directory in your system for git 
   
1. initialize the directory 
   ````
   cd  'your directory'
   git init
   ````
1. clone the remote repository into the local repository 
   ````
   git clone https://github.com/hmenjo/RHICf-library.git
   ````
### Development of the code 
1. 


### Useful git commands 
- delete an empty directory  
    Git does not control the directory. Even the directory was removed in the remote repository, the derectory in your local system is not removed automatically. Execute the following commands for removing such empty directory.  
    ````
    git clean -fd 'directory name' 
    or 
    git clean -fd (for removing all empty directories under the current directory) 
    ````