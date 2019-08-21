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
1. Download the all updates from the remote repository into your local repository 
   ````
   git pull 
   ````
1. Work your codes.   
   If you create new files or have any modifications of the present files, please add as 
   ````
   git add "file name"
   ```` 
   For check the status, use `git status`
1. Commit your updates into your local repository 
   ````
   git commit -m "comments about your updates"
   ````
1. Upload your local repository to the remote repository 
   ````
   git push 
   ````



### Useful git commands 
- check 
  
- delete an empty directory  
    Git does not control the directory. Even the directory was removed in the remote repository, the derectory in your local system is not removed automatically. Execute the following commands for removing such empty directory.  
    ````
    git clean -fd 'directory name' 
    or 
    git clean -fd (for removing all empty directories under the current directory) 
    ````